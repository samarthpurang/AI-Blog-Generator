# New Developer Guide - Feature Development

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Development Workflow](#development-workflow)
3. [File-by-File Guide](#file-by-file-guide)
4. [Creating a New Feature](#creating-a-new-feature)
5. [Best Practices](#best-practices)
6. [Common Patterns](#common-patterns)

---

## Architecture Overview

This codebase follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│                   Routes Layer                   │
│         (API Endpoints & OpenAPI Docs)          │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│            Application Layer                     │
│        (Commands, Queries, Services)            │
└────────────┬───────────────────┬────────────────┘
             │                   │
┌────────────▼────────────┐  ┌──▼─────────────────┐
│     Domain Layer        │  │  Infrastructure     │
│   (Entities, Types)     │  │  (Repositories, DB) │
└─────────────────────────┘  └────────────────────┘
```

### Key Principles

1. **Domain-Driven Design**: Business logic lives in entities
2. **CQRS Pattern**: Separate read (Query) and write (Command) operations
3. **Dependency Injection**: Use interfaces and dependency injection
4. **Type Safety**: Leverage TypeScript and Zod for runtime validation
5. **Immutability**: Entities return new instances on updates

---

## Development Workflow

### Recommended Order of File Creation

When creating a new feature, follow this order:

```
1. constants.ts    → Define enums and static values
2. types.ts        → TypeScript type definitions
3. schema (DB)     → Database table definition
4. dto.ts          → API validation schemas
5. entity.ts       → Domain model with business logic
6. mapper.ts       → Transform between layers
7. repo.ts         → Database operations
8. utils.ts        → Helper functions (if needed)
9. query/*.ts      → Read operations
10. command/*.ts   → Write operations
11. routes.ts      → API endpoints
```

---

## File-by-File Guide

### 1. Constants File (`*.constants.ts`)

**Purpose**: Define all static values, enums, and configuration constants for the feature.

**When to Create**: Always start here. This establishes the vocabulary for your domain.

**Step-by-Step Guide**:

```typescript
// 1. Define all possible status values as const arrays
export const BLOG_STATUS = [
	"draft",
	"generated",
	"published",
	"archived",
] as const;

// 2. Define other enum-like values
export const BLOG_LEN = ["short", "medium", "long"] as const;

// 3. Define configuration objects that use the enums
export const WORD_LIMIT_MAP: Record<
	(typeof BLOG_LEN)[number],  // Extract union type from array
	{
		min: number;
		max: number;
	}
> = {
	short: { min: 500, max: 800 },
	medium: { min: 800, max: 1500 },
	long: { min: 1500, max: 3000 },
};

// 4. Add more domain-specific enums
export const BLOG_AUDIENCE = ["beginner", "intermediate", "expert"] as const;
export const BLOG_TYPE = [
	"informative",
	"technical",
	"opinion",
	// ... more types
] as const;
```

**Key Points**:
- Use `as const` to create readonly arrays that TypeScript can use for type inference
- Group related constants together
- Use SCREAMING_SNAKE_CASE for constant names
- Constants should be pure data - no logic here

---

### 2. Types File (`*.types.ts`)

**Purpose**: Define TypeScript types derived from constants and domain-specific data structures.

**When to Create**: After constants, before entity.

**Step-by-Step Guide**:

```typescript
import type {
	BLOG_AUDIENCE,
	BLOG_LEN,
	BLOG_STATUS,
} from "./blog.constants";

// 1. Create union types from constant arrays
export type BlogStatus = (typeof BLOG_STATUS)[number];
// Results in: "draft" | "generated" | "published" | "archived"

export type BlogLength = (typeof BLOG_LEN)[number];
export type BlogAudience = (typeof BLOG_AUDIENCE)[number];

// 2. Define complex domain types
export type SEO = {
	title: string;
	description: string;
	keywords: string[];
};

// 3. Define recursive types if needed
export type TOC = {
	title: string;
	subsections?: TOC[];  // Self-referencing for nested structure
};

// 4. Define result/output types
export type BlogHeroImageResult = {
	imageUrl: string;
	altText: string;
	prompt?: string;
};
```

**Key Points**:
- Use `type` instead of `interface` for union types and complex mappings
- Keep types pure - no classes or implementations
- Use optional properties (`?`) where appropriate
- Document complex types with JSDoc comments

---

### 3. Database Schema (`db/schema/*.ts`)

**Purpose**: Define the database table structure using Drizzle ORM.

**When to Create**: After types are defined.

**Step-by-Step Guide**:

```typescript
import {
	index,
	jsonb,
	pgTable,
	text,
	timestamp,
	unique,
	uuid,
	varchar,
} from "drizzle-orm/pg-core";
import type {
	BlogAudience,
	BlogLength,
	BlogStatus,
	BlogTone,
	BlogType,
	SEO,
	TOC,
} from "@/features/blog/blog.types";

// 1. Define the table with pgTable
export const blogs = pgTable(
	"blogs",  // Table name in database
	{
		// 2. Define primary key
		id: uuid("id").primaryKey(),
		
		// 3. Define required fields with .notNull()
		title: varchar("title", { length: 256 }).notNull(),
		
		// 4. Define fields with types from your types file
		status: varchar("status", { length: 16 })
			.$type<BlogStatus>()  // Use custom TypeScript type
			.default("draft")
			.notNull(),
		
		// 5. Define nullable fields (omit .notNull())
		slug: varchar("slug", { length: 160 }),
		
		// 6. Use jsonb for complex objects
		toc: jsonb("toc").$type<TOC[]>(),
		seo: jsonb("seo").$type<SEO>(),
		
		// 7. Use text for long strings
		content_md: text("content_md"),
		
		// 8. Define timestamp fields
		published_at: timestamp("published_at", { withTimezone: true }),
		created_at: timestamp("created_at", { withTimezone: true })
			.defaultNow()
			.notNull(),
		updated_at: timestamp("updated_at", { withTimezone: true })
			.defaultNow()
			.notNull(),
	},
	// 9. Define indexes and constraints
	(table) => [
		unique("blogs_slug_key").on(table.slug),
		index("blogs_title_index").on(table.title),
	],
);
```

**Column Type Selection Guide**:
- `uuid()`: For IDs (preferred over auto-increment)
- `varchar(length)`: For strings with known max length
- `text()`: For unlimited length strings
- `jsonb()`: For complex objects/arrays (use `.$type<>()` for TypeScript types)
- `timestamp()`: For dates (use `{ withTimezone: true }`)
- `integer()`, `boolean()`: For numbers and booleans

**Key Points**:
- Use snake_case for database column names
- Always add `.notNull()` for required fields
- Add indexes on frequently queried columns
- Use unique constraints where appropriate
- Add default values with `.default()`

---

### 4. DTO File (`*.dto.ts`)

**Purpose**: Define Data Transfer Objects with Zod schemas for request/response validation.

**When to Create**: After database schema is defined.

**Step-by-Step Guide**:

```typescript
import { z } from "zod";
import { paginationSchema } from "../common/common.dto";
import {
	BLOG_AUDIENCE,
	BLOG_LEN,
	BLOG_STATUS,
	BLOG_TONE,
	BLOG_TYPE,
} from "./blog.constants";
import type { TOC } from "./blog.types";

// 1. Define nested schemas if needed
const tocSchema: z.ZodType<TOC> = z.object({
	title: z.string().min(1, "TOC title is required"),
	subsections: z.array(z.lazy(() => tocSchema)).optional(),  // Recursive
});

// 2. Create base schema with all possible fields
const blogBaseSchema = z.object({
	// Required fields
	title: z
		.string()
		.min(1, "Title is required")
		.max(256, "Title must not exceed 256 characters")
		.trim(),

	// Enums with validation
	status: z.enum(BLOG_STATUS).default("draft"),
	type: z.enum(BLOG_TYPE),
	lengthType: z.enum(BLOG_LEN),
	
	// Nullable fields
	slug: z
		.string()
		.max(160, "Slug must not exceed 160 characters")
		.regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/, "Slug must be URL-friendly")
		.nullable()
		.optional(),
	
	heroImageUrl: z.string().url().nullable().optional(),
	toc: z.array(tocSchema).nullable().optional(),
	contentMd: z.string().nullable().optional(),
});

// 3. Create specific schemas for different operations

// CREATE: Select only fields needed for creation
export const blogCreateSchema = blogBaseSchema.pick({
	title: true,
	type: true,
	lengthType: true,
	tone: true,
	audience: true,
	slug: true,
	toc: true,
});

// UPDATE: Make all fields optional
export const blogUpdateSchema = blogBaseSchema
	.extend({
		status: z.enum(BLOG_STATUS),
	})
	.partial();  // Makes all fields optional

// RESPONSE: Add metadata fields
export const blogResponseSchema = blogBaseSchema.extend({
	id: z.string().uuid(),
	publishedAt: z.date().nullable(),
	createdAt: z.date(),
	updatedAt: z.date(),
});

// 4. Create filter schemas for querying
const blogFiltersSchema = z.object({
	status: z.enum(BLOG_STATUS).optional(),
	title: z.string().optional(),
	slug: z.string().optional(),
});

// 5. Combine with pagination
export const blogQuerySchema = paginationSchema.merge(blogFiltersSchema);

// 6. Export TypeScript types from schemas
export type BlogCreateInput = z.infer<typeof blogCreateSchema>;
export type BlogUpdateInput = z.infer<typeof blogUpdateSchema>;
export type BlogResponse = z.infer<typeof blogResponseSchema>;
export type BlogFiltersSchema = z.infer<typeof blogFiltersSchema>;
```

**Zod Validation Patterns**:
- `.min(n)` / `.max(n)`: String length validation
- `.email()` / `.url()`: Format validation
- `.regex()`: Custom pattern matching
- `.nullable()`: Allow null values
- `.optional()`: Allow undefined values
- `.default()`: Provide default value
- `.trim()`: Auto-trim strings

**Key Points**:
- Use `z.enum()` for constants defined in constants file
- Create a base schema, then derive specific schemas with `.pick()`, `.omit()`, `.extend()`, `.partial()`
- Always export both schemas and inferred types
- Add descriptive error messages to validations
- Use `.nullable()` for database null fields
- Use `.optional()` for fields that might not be provided

---

### 5. Entity File (`*.entity.ts`)

**Purpose**: Define the domain model with business logic and behavior.

**When to Create**: After DTOs are defined.

**Step-by-Step Guide**:

```typescript
import { generateUUID } from "../../lib/id";
import type {
	BlogAudience,
	BlogLength,
	BlogStatus,
	BlogTone,
	BlogType,
	SEO,
	TOC,
} from "./blog.types";
import { generateSlug } from "./blog.utils";

// 1. Define Props Types
export type BlogProps = {
	id: string;
	slug?: string | null;
	title: string;
	status: BlogStatus;
	type: BlogType;
	lengthType: BlogLength;
	tone: BlogTone;
	audience: BlogAudience;
	heroImageUrl?: string | null;
	toc?: TOC[] | null;
	contentMd?: string | null;
	seo?: SEO | null;
	publishedAt?: Date | null;
	createdAt: Date;
	updatedAt: Date;
};

// 2. Define helper types for creation and updates
export type NewBlogProps = Omit<
	BlogProps,
	"id" | "createdAt" | "updatedAt" | "publishedAt"
>;

export type UpdateBlogProps = Partial<Omit<NewBlogProps, "createdBy">>;

// 3. Create Entity Class
class BlogEntity {
	// 4. Define properties (match BlogProps)
	public id: string;
	public slug: string | null;
	public title: string;
	public status: BlogStatus;
	public type: BlogType;
	public lengthType: BlogLength;
	public tone: BlogTone;
	public audience: BlogAudience;
	public heroImageUrl: string | null;
	public toc: TOC[] | null;
	public contentMd: string | null;
	public seo: SEO | null;
	public publishedAt: Date | null;
	public createdAt: Date;
	public updatedAt: Date;

	// 5. Constructor - Initialize all properties
	constructor(props: BlogProps) {
		this.id = props.id;
		this.slug = props.slug ?? null;
		this.title = props.title;
		this.status = props.status;
		this.type = props.type;
		this.lengthType = props.lengthType;
		this.tone = props.tone;
		this.audience = props.audience;
		this.heroImageUrl = props.heroImageUrl ?? null;
		this.toc = props.toc ?? null;
		this.contentMd = props.contentMd ?? null;
		this.seo = props.seo ?? null;
		this.publishedAt = props.publishedAt ?? null;
		this.createdAt = props.createdAt;
		this.updatedAt = props.updatedAt;
	}

	// 6. Static Factory Method - Creates new instances
	public static create(props: NewBlogProps): BlogEntity {
		const id = generateUUID();
		const createdAt = new Date();
		const updatedAt = new Date();

		// Auto-generate derived fields
		const slug = props.slug ?? generateSlug(props.title);

		return new BlogEntity({
			id,
			createdAt,
			updatedAt,
			slug,
			...props,
			status: props.status ?? "draft",
		});
	}

	// 7. Update Method - Returns new instance (immutability)
	public update(props: UpdateBlogProps): BlogEntity {
		const updated = new BlogEntity({
			...this,
			...props,
			updatedAt: new Date(),
		});

		// Handle side effects of updates
		if (props.title && !props.slug) {
			updated.slug = generateSlug(props.title);
		}

		return updated;
	}

	// 8. Domain Methods - Business logic specific to entity
	
	/**
	 * Publishes the blog post
	 */
	public publish(): BlogEntity {
		return new BlogEntity({
			...this,
			status: "published",
			publishedAt: new Date(),
			updatedAt: new Date(),
		});
	}

	/**
	 * Archives the blog post
	 */
	public archive(): BlogEntity {
		return new BlogEntity({
			...this,
			status: "archived",
			updatedAt: new Date(),
		});
	}

	/**
	 * Sets the blog status back to draft
	 */
	public setToDraft(): BlogEntity {
		return new BlogEntity({
			...this,
			status: "draft",
			publishedAt: null,
			updatedAt: new Date(),
		});
	}
}

export default BlogEntity;
```

**Entity Design Principles**:

1. **Immutability**: All methods return NEW instances, never modify `this`
2. **Encapsulation**: Business logic lives here, not in services
3. **Validation**: Constructor validates invariants
4. **Factory Methods**: Use `static create()` for new instances
5. **Domain Methods**: Methods that represent business operations

**Key Points**:
- Use `??` operator for nullable field defaults
- Always return new instances from methods (immutability)
- Add JSDoc comments to public methods
- Keep business rules in entity, not in services
- Use descriptive method names that represent business actions

---

### 6. Mapper File (`*.mapper.ts`)

**Purpose**: Transform data between layers (Database ↔ Entity ↔ API).

**When to Create**: After entity is defined.

**Step-by-Step Guide**:

```typescript
import type { InferInsertModel, InferSelectModel } from "drizzle-orm";
import type { blogs } from "../../db/schema/blogs";
import type { BlogResponse } from "./blog.dto";
import BlogEntity from "./blog.entity";

// 1. Define Record Types from Schema
type BlogRecord = InferSelectModel<typeof blogs>;  // DB → App
type BlogInsert = InferInsertModel<typeof blogs>;  // App → DB

// 2. Create Mapper Class
export class BlogMapper {
	// 3. DB Record → Entity (for reading from DB)
	static toEntity(record: BlogRecord): BlogEntity {
		return new BlogEntity({
			// Map snake_case DB fields to camelCase entity props
			id: record.id,
			slug: record.slug,
			title: record.title,
			status: record.status,
			type: record.type,
			lengthType: record.length_type,  // Note: snake_case → camelCase
			tone: record.tone,
			audience: record.audience,
			heroImageUrl: record.hero_image_url,
			toc: record.toc,
			seo: record.seo,
			contentMd: record.content_md,
			publishedAt: record.published_at,
			createdAt: record.created_at,
			updatedAt: record.updated_at,
		});
	}

	// 4. Entity → DB Record (for writing to DB)
	static toPersistence(entity: BlogEntity): BlogInsert {
		return {
			// Map camelCase entity props to snake_case DB fields
			id: entity.id,
			slug: entity.slug,
			title: entity.title,
			status: entity.status,
			type: entity.type,
			length_type: entity.lengthType,  // Note: camelCase → snake_case
			tone: entity.tone,
			audience: entity.audience,
			hero_image_url: entity.heroImageUrl,
			toc: entity.toc,
			content_md: entity.contentMd,
			seo: entity.seo,
			published_at: entity.publishedAt,
			created_at: entity.createdAt,
			updated_at: entity.updatedAt,
		};
	}

	// 5. Entity → API Response (for API responses)
	static toJson(entity: BlogEntity): BlogResponse {
		return {
			// API uses camelCase, matches entity
			id: entity.id,
			slug: entity.slug,
			title: entity.title,
			status: entity.status,
			type: entity.type,
			lengthType: entity.lengthType,
			tone: entity.tone,
			audience: entity.audience,
			heroImageUrl: entity.heroImageUrl,
			toc: entity.toc,
			contentMd: entity.contentMd,
			publishedAt: entity.publishedAt,
			createdAt: entity.createdAt,
			updatedAt: entity.updatedAt,
		};
	}
}

export default BlogMapper;
```

**Mapping Rules**:
- **Database**: `snake_case` (e.g., `length_type`)
- **Entity**: `camelCase` (e.g., `lengthType`)
- **API/DTO**: `camelCase` (e.g., `lengthType`)

**Key Points**:
- Use static methods (no need to instantiate mapper)
- Be careful with snake_case ↔ camelCase conversions
- Use Drizzle's `InferSelectModel` and `InferInsertModel` types
- Keep mappers pure - no business logic here
- All methods should be synchronous transformations

---

### 7. Repository File (`*.repo.ts`)

**Purpose**: Handle all database operations (data access layer).

**When to Create**: After mapper is defined.

**Step-by-Step Guide**:

```typescript
import type { SQLWrapper } from "drizzle-orm";
import {
	and,
	count,
	DrizzleQueryError,
	desc,
	eq,
	ilike,
	inArray,
} from "drizzle-orm";
import { db } from "../../db";
import { blogs } from "../../db/schema/blogs";
import { RepositoryError } from "../common/common.errors";
import type { PaginationOptions } from "../common/common.types";
import type BlogEntity from "./blog.entity";
import BlogMapper from "./blog.mapper";
import type { BlogStatus } from "./blog.types";

// 1. Define Filter Types
export type BlogFilters = {
	status?: BlogStatus;
	title?: string;
	slug?: string;
};

// 2. Define Repository Interface
export interface IBlogRepository {
	findById: (id: string) => Promise<BlogEntity | null>;
	findBySlug: (slug: string) => Promise<BlogEntity | null>;
	findAll: (
		filters?: BlogFilters,
		pagination?: PaginationOptions,
	) => Promise<BlogEntity[]>;
	findByIds: (ids: string[]) => Promise<BlogEntity[]>;
	getTotalCount: (filters?: BlogFilters) => Promise<number>;
	save: (entity: BlogEntity) => Promise<BlogEntity>;
	delete: (id: string) => Promise<void>;
}

// 3. Implement Repository Class
export class BlogRepository implements IBlogRepository {
	constructor(private readonly database = db) {}

	// 4. Helper: Build WHERE conditions from filters
	private buildWhereConditions(filters: BlogFilters) {
		const conditions: SQLWrapper[] = [];

		if (filters.status) {
			conditions.push(eq(blogs.status, filters.status));
		}

		if (filters.title) {
			conditions.push(ilike(blogs.title, `%${filters.title}%`));
		}

		if (filters.slug) {
			conditions.push(eq(blogs.slug, filters.slug));
		}

		return conditions.length > 0 ? and(...conditions) : undefined;
	}

	// 5. Find all with filters and pagination
	async findAll(
		filters?: BlogFilters,
		pagination?: PaginationOptions,
	): Promise<BlogEntity[]> {
		try {
			const whereConditions = filters
				? this.buildWhereConditions(filters)
				: undefined;

			const query = this.database
				.select()
				.from(blogs)
				.where(whereConditions)
				.orderBy(desc(blogs.created_at));

			const queryWithPagination = pagination
				? query
						.limit(pagination.limit)
						.offset((pagination.page - 1) * pagination.limit)
				: query;

			const results = await queryWithPagination;
			return results.map((record) => BlogMapper.toEntity(record));
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to find blogs: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 6. Find single record by ID
	async findById(id: string): Promise<BlogEntity | null> {
		try {
			const result = await this.database
				.select()
				.from(blogs)
				.where(eq(blogs.id, id))
				.limit(1);

			const record = result[0];
			return record ? BlogMapper.toEntity(record) : null;
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to find blog by ID: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 7. Find single record by unique field
	async findBySlug(slug: string): Promise<BlogEntity | null> {
		try {
			const result = await this.database
				.select()
				.from(blogs)
				.where(eq(blogs.slug, slug))
				.limit(1);

			const record = result[0];
			return record ? BlogMapper.toEntity(record) : null;
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to find blog by slug: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 8. Find multiple by IDs
	async findByIds(ids: string[]): Promise<BlogEntity[]> {
		try {
			if (ids.length === 0) {
				return [];
			}

			const results = await this.database
				.select()
				.from(blogs)
				.where(inArray(blogs.id, ids));

			return results.map((record) => BlogMapper.toEntity(record));
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to find blogs by IDs: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 9. Get total count with filters
	async getTotalCount(filters?: BlogFilters): Promise<number> {
		try {
			const whereConditions = filters
				? this.buildWhereConditions(filters)
				: undefined;

			const result = await this.database
				.select({ count: count() })
				.from(blogs)
				.where(whereConditions);

			return result[0]?.count || 0;
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to count blogs: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 10. Save (insert or update) - UPSERT pattern
	async save(entity: BlogEntity): Promise<BlogEntity> {
		try {
			const persistenceData = BlogMapper.toPersistence(entity);

			const result = await this.database
				.insert(blogs)
				.values(persistenceData)
				.onConflictDoUpdate({
					target: blogs.id,  // Conflict on ID
					set: {
						// Update all mutable fields
						slug: persistenceData.slug,
						title: persistenceData.title,
						status: persistenceData.status,
						type: persistenceData.type,
						length_type: persistenceData.length_type,
						tone: persistenceData.tone,
						audience: persistenceData.audience,
						hero_image_url: persistenceData.hero_image_url,
						toc: persistenceData.toc,
						seo: persistenceData.seo,
						content_md: persistenceData.content_md,
						published_at: persistenceData.published_at,
						updated_at: new Date(),
					},
				})
				.returning();

			const savedRecord = result[0];
			if (!savedRecord) {
				throw new RepositoryError("Failed to save blog: No record returned");
			}

			return BlogMapper.toEntity(savedRecord);
		} catch (error: unknown) {
			if (error instanceof DrizzleQueryError) {
				throw new RepositoryError(`Database error: ${error.cause?.message}`);
			}
			throw new RepositoryError(
				`Failed to save blog: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}

	// 11. Delete
	async delete(id: string): Promise<void> {
		try {
			await this.database.delete(blogs).where(eq(blogs.id, id));
		} catch (error: unknown) {
			throw new RepositoryError(
				`Failed to delete blog: ${
					error instanceof Error ? error.message : String(error)
				}`,
			);
		}
	}
}

// 12. Export singleton instance
export const blogRepository = new BlogRepository(db);
export default blogRepository;
```

**Drizzle ORM Query Patterns**:
- `eq()`: Equality check (`WHERE field = value`)
- `ilike()`: Case-insensitive LIKE (`WHERE field ILIKE '%value%'`)
- `inArray()`: IN clause (`WHERE field IN (values)`)
- `and()`: Combine conditions with AND
- `or()`: Combine conditions with OR
- `desc()`: Sort descending
- `count()`: Count records

**Key Points**:
- Use interface for easy mocking in tests
- Always wrap database calls in try-catch
- Throw custom `RepositoryError` with context
- Use `.limit(1)` for single record queries
- Map database records to entities using mapper
- Use upsert pattern (insert + onConflictDoUpdate) for save
- Extract filter building to helper method
- Return entities, not raw database records

---

### 8. Utils File (`*.utils.ts`)

**Purpose**: Helper functions specific to the feature.

**When to Create**: As needed when you have reusable logic.

**Step-by-Step Guide**:

```typescript
import type { TOC } from "./blog.types";

/**
 * Generates a URL-friendly slug from a title
 * @param title - The blog title
 * @returns A URL-friendly slug string
 */
export function generateSlug(title: string): string {
	return (
		title
			.toLowerCase()
			.trim()
			// Replace spaces and special characters with hyphens
			.replace(/[^\w\s-]/g, "")
			.replace(/[\s_-]+/g, "-")
			.replace(/^-+|-+$/g, "")
	);
}

/**
 * Converts a hierarchical TOC structure to markdown format
 * @param toc - The table of contents array
 * @param prefix - Current numbering prefix
 * @param indent - Current indentation level
 * @returns Formatted markdown string
 */
export function convertTocToMarkdown(
	toc: TOC[],
	prefix = "",
	indent = 0,
): string {
	const lines: string[] = [];
	const indentation = "   ".repeat(indent);

	toc.forEach((item, index) => {
		const number = prefix ? `${prefix}.${index + 1}` : `${index + 1}`;
		lines.push(`${indentation}${number}. ${item.title}`);

		if (item.subsections && item.subsections.length > 0) {
			lines.push(convertTocToMarkdown(item.subsections, number, indent + 1));
		}
	});

	return lines.join("\n");
}
```

**Key Points**:
- Keep functions pure (no side effects)
- Add JSDoc comments explaining purpose and parameters
- Make functions testable
- Use TypeScript types for parameters and return values

---

### 9. Query Files (`query/*.query.ts`)

**Purpose**: Handle READ operations (CQRS pattern).

**When to Create**: After repository is ready.

**Step-by-Step Guide**:

```typescript
// File: query/get-blog.query.ts
import { NotFoundError } from "../../common/common.errors";
import type BlogEntity from "../blog.entity";
import { blogRepository } from "../blog.repo";

/**
 * Query to get a single blog by ID
 */
export class GetBlogQuery {
	constructor(private readonly repository = blogRepository) {}

	async execute(id: string): Promise<BlogEntity> {
		// 1. Fetch from repository
		const blog = await this.repository.findById(id);

		// 2. Handle not found case
		if (!blog) {
			throw new NotFoundError(`Blog with ID ${id} not found`);
		}

		// 3. Return entity
		return blog;
	}
}

// File: query/list-blogs.query.ts
import type { PaginationOptions } from "../../common/common.types";
import type BlogEntity from "../blog.entity";
import { type BlogFilters, blogRepository } from "../blog.repo";

type ListBlogsResult = {
	blogs: BlogEntity[];
	total: number;
	totalPages: number;
};

/**
 * Query to list blogs with filtering and pagination
 */
export class ListBlogsQuery {
	constructor(private readonly repository = blogRepository) {}

	async execute(
		filters: BlogFilters,
		pagination: PaginationOptions,
	): Promise<ListBlogsResult> {
		// 1. Get filtered blogs
		const blogs = await this.repository.findAll(filters, pagination);

		// 2. Get total count for pagination
		const total = await this.repository.getTotalCount(filters);

		// 3. Calculate total pages
		const totalPages = Math.ceil(total / pagination.limit);

		// 4. Return result with metadata
		return {
			blogs,
			total,
			totalPages,
		};
	}
}
```

**Query Patterns**:
- Single item queries (e.g., `GetBlogQuery`)
- List queries with pagination (e.g., `ListBlogsQuery`)
- Specialized queries (e.g., `GetBlogBySlugQuery`)

**Key Points**:
- Queries are read-only - never modify data
- Throw domain-specific errors (NotFoundError, etc.)
- Use dependency injection for repository
- Add JSDoc comments
- Return entities or domain objects, not DTOs

---

### 10. Command Files (`command/*.command.ts`)

**Purpose**: Handle WRITE operations (CQRS pattern).

**When to Create**: After repository is ready.

**Step-by-Step Guide**:

```typescript
// File: command/generate-blog.command.ts
import type { BlogCreateInput } from "../blog.dto";
import BlogEntity from "../blog.entity";
import { blogRepository } from "../blog.repo";

/**
 * Command to create a new blog
 */
export class GenerateBlogCommand {
	constructor(private readonly repository = blogRepository) {}

	async execute(input: BlogCreateInput): Promise<BlogEntity> {
		// 1. Create entity using factory method
		const blog = BlogEntity.create({
			title: input.title,
			type: input.type,
			lengthType: input.lengthType,
			tone: input.tone,
			audience: input.audience,
			slug: input.slug ?? undefined,
			toc: input.toc ?? undefined,
		});

		// 2. Save to database
		const savedBlog = await this.repository.save(blog);

		// 3. Trigger side effects (if needed)
		// e.g., trigger AI generation pipeline
		// await this.pipelineExecutor.execute(savedBlog);

		// 4. Return the saved entity
		return savedBlog;
	}
}

// File: command/update-blog.command.ts
import { NotFoundError } from "../../common/common.errors";
import type { BlogUpdateInput } from "../blog.dto";
import type BlogEntity from "../blog.entity";
import { blogRepository } from "../blog.repo";

/**
 * Command to update an existing blog
 */
export class UpdateBlogCommand {
	constructor(private readonly repository = blogRepository) {}

	async execute(id: string, input: BlogUpdateInput): Promise<BlogEntity> {
		// 1. Fetch existing entity
		const existingBlog = await this.repository.findById(id);
		if (!existingBlog) {
			throw new NotFoundError(`Blog with ID ${id} not found`);
		}

		// 2. Update entity (returns new instance)
		const updatedBlog = existingBlog.update(input);

		// 3. Save updated entity
		const savedBlog = await this.repository.save(updatedBlog);

		// 4. Return saved entity
		return savedBlog;
	}
}

// File: command/delete-blog.command.ts
import { NotFoundError } from "../../common/common.errors";
import { blogRepository } from "../blog.repo";

/**
 * Command to delete a blog
 */
export class DeleteBlogCommand {
	constructor(private readonly repository = blogRepository) {}

	async execute(id: string): Promise<void> {
		// 1. Check if exists
		const blog = await this.repository.findById(id);
		if (!blog) {
			throw new NotFoundError(`Blog with ID ${id} not found`);
		}

		// 2. Delete from database
		await this.repository.delete(id);
	}
}
```

**Command Patterns**:
- Create commands (e.g., `GenerateBlogCommand`)
- Update commands (e.g., `UpdateBlogCommand`)
- Delete commands (e.g., `DeleteBlogCommand`)
- Bulk operations (e.g., `BulkArchiveBlogsCommand`)

**Key Points**:
- Commands can modify state
- Always validate entity exists before update/delete
- Use entity methods for business logic
- Commands may trigger side effects (events, jobs, etc.)
- Use dependency injection
- Return entities or void

---

### 11. Routes File (`*.routes.ts`)

**Purpose**: Define API endpoints with OpenAPI documentation.

**When to Create**: Last step after all other files are ready.

**Step-by-Step Guide**:

```typescript
import { createRoute } from "@hono/zod-openapi";
import { z } from "zod";
import { createHonoApp } from "@/app";
import { isAuthenticated } from "@/middleware/auth.middleware";
import {
	type BlogCreateInput,
	blogCreateSchema,
	blogQuerySchema,
	blogResponseSchema,
	blogUpdateSchema,
} from "./blog.dto";
import BlogMapper from "./blog.mapper";
import { DeleteBlogCommand } from "./command/delete-blog.command";
import { GenerateBlogCommand } from "./command/generate-blog.command";
import { UpdateBlogCommand } from "./command/update-blog.command";
import { GetBlogQuery } from "./query/get-blog.query";
import { GetBlogBySlugQuery } from "./query/get-blog-by-slug.query";
import { ListBlogsQuery } from "./query/list-blogs.query";

// 1. Create router
export const blogRouter = createHonoApp();

// 2. Apply middleware
blogRouter.use(isAuthenticated);

// ============================================================================
// ROUTE DEFINITIONS
// ============================================================================

// 3. Define routes with OpenAPI specs
const createBlogRoute = createRoute({
	method: "post",
	path: "/blogs",
	request: {
		body: {
			content: {
				"application/json": {
					schema: blogCreateSchema,
				},
			},
		},
	},
	responses: {
		201: {
			content: {
				"application/json": {
					schema: blogResponseSchema,
				},
			},
			description: "Blog created successfully",
		},
	},
	summary: "Create a new blog",
	description: "Creates a new blog and triggers generation pipeline.",
	tags: ["Blog"],
});

const listBlogsRoute = createRoute({
	method: "get",
	path: "/blogs",
	request: {
		query: blogQuerySchema,
	},
	responses: {
		200: {
			content: {
				"application/json": {
					schema: z.object({
						data: z.array(blogResponseSchema),
						pagination: z.object({
							page: z.number(),
							limit: z.number(),
							total: z.number(),
							totalPages: z.number(),
						}),
					}),
				},
			},
			description: "List of blogs",
		},
	},
	summary: "List all blogs",
	description: "Get paginated list with filters.",
	tags: ["Blog"],
});

// ... more route definitions

// ============================================================================
// ROUTE HANDLERS
// ============================================================================

// 4. Implement handlers
blogRouter.openapi(createBlogRoute, async (c) => {
	// Extract validated data
	const body = c.req.valid("json");

	// Execute command
	const generateBlogCommand = new GenerateBlogCommand();
	const blog = await generateBlogCommand.execute(body as BlogCreateInput);

	// Return response
	return c.json(BlogMapper.toJson(blog), 201);
});

blogRouter.openapi(listBlogsRoute, async (c) => {
	// Extract query params
	const query = c.req.valid("query");
	const { page = 1, limit = 10, status, title, slug } = query;

	// Build filters
	const filters = { status, title, slug };

	// Execute query
	const listBlogsQuery = new ListBlogsQuery();
	const result = await listBlogsQuery.execute(filters, { page, limit });

	// Map to JSON
	const data = result.blogs.map((blog) => BlogMapper.toJson(blog));

	// Return response
	return c.json({
		data,
		pagination: {
			page,
			limit,
			total: result.total,
			totalPages: result.totalPages,
		},
	});
});

// ... more handlers
```

**Route Structure**:
1. **Route Definition**: OpenAPI spec with method, path, request/response schemas
2. **Route Handler**: Implementation using commands/queries

**Key Points**:
- Use `createRoute` for OpenAPI documentation
- Apply middleware with `.use()`
- Validate request data with schemas
- Use commands for writes, queries for reads
- Map entities to JSON responses with mapper
- Return appropriate HTTP status codes
- Add descriptive summaries and descriptions
- Group related endpoints with tags

---

## Creating a New Feature

### Quick Checklist

When creating a new feature (e.g., "Post"), follow this checklist:

```
□ 1. Create post.constants.ts
   - Define all enums and static values

□ 2. Create post.types.ts
   - Define TypeScript types from constants
   - Define complex domain types

□ 3. Create db/schema/posts.ts
   - Define database table schema
   - Add indexes and constraints

□ 4. Create post.dto.ts
   - Define Zod validation schemas
   - Create input/output types

□ 5. Create post.entity.ts
   - Define entity class with business logic
   - Add factory methods and domain methods

□ 6. Create post.mapper.ts
   - Create mapping functions between layers

□ 7. Create post.repo.ts
   - Define repository interface
   - Implement database operations

□ 8. Create post.utils.ts (if needed)
   - Add helper functions

□ 9. Create query/ files
   - GetPostQuery
   - ListPostsQuery
   - Other read operations

□ 10. Create command/ files
   - CreatePostCommand
   - UpdatePostCommand
   - DeletePostCommand
   - Other write operations

□ 11. Create post.routes.ts
   - Define API endpoints
   - Implement route handlers

□ 12. Register routes in src/routers/index.ts
   - Import and mount router
```

---

## Best Practices

### Code Organization

1. **One Responsibility Per File**: Each file should have a single, clear purpose
2. **Consistent Naming**: Use feature name as prefix (e.g., `blog.entity.ts`)
3. **Barrel Exports**: Use index.ts files to re-export commonly used items
4. **Folder Structure**: Group related files (queries, commands) in subfolders

### Type Safety

1. **Use Strict TypeScript**: Enable strict mode in tsconfig
2. **Avoid `any`**: Use `unknown` and type guards instead
3. **Derive Types**: Use `z.infer<>` and `typeof` to derive types
4. **Type Imports**: Use `import type` for type-only imports

### Error Handling

1. **Custom Errors**: Create domain-specific error classes
2. **Error Context**: Include helpful context in error messages
3. **Try-Catch**: Wrap database operations in try-catch
4. **Rethrow**: Convert database errors to domain errors

### Testing

1. **Unit Tests**: Test entities, utils, mappers in isolation
2. **Integration Tests**: Test repositories with real database
3. **E2E Tests**: Test API endpoints end-to-end
4. **Mocking**: Mock repositories in command/query tests

### Performance

1. **Database Indexes**: Add indexes on frequently queried columns
2. **Pagination**: Always paginate list endpoints
3. **Select Specific Fields**: Don't always select all columns
4. **Caching**: Consider caching for read-heavy operations

---

## Common Patterns

### Pattern 1: Entity Factory Method

```typescript
class BlogEntity {
	static create(props: NewBlogProps): BlogEntity {
		// Generate IDs and timestamps
		const id = generateUUID();
		const createdAt = new Date();
		const updatedAt = new Date();
		
		// Apply defaults and transformations
		const slug = props.slug ?? generateSlug(props.title);
		
		// Create instance
		return new BlogEntity({
			id,
			createdAt,
			updatedAt,
			slug,
			...props,
		});
	}
}
```

### Pattern 2: Repository Upsert

```typescript
async save(entity: BlogEntity): Promise<BlogEntity> {
	const data = BlogMapper.toPersistence(entity);
	
	const result = await this.database
		.insert(blogs)
		.values(data)
		.onConflictDoUpdate({
			target: blogs.id,
			set: { ...data, updated_at: new Date() },
		})
		.returning();
	
	return BlogMapper.toEntity(result[0]);
}
```

### Pattern 3: Query with Pagination

```typescript
async execute(filters: Filters, pagination: PaginationOptions) {
	const items = await this.repository.findAll(filters, pagination);
	const total = await this.repository.getTotalCount(filters);
	const totalPages = Math.ceil(total / pagination.limit);
	
	return { items, total, totalPages };
}
```

### Pattern 4: Command with Validation

```typescript
async execute(id: string, input: UpdateInput): Promise<Entity> {
	// 1. Fetch existing
	const existing = await this.repository.findById(id);
	if (!existing) {
		throw new NotFoundError(`Not found: ${id}`);
	}
	
	// 2. Update using entity method
	const updated = existing.update(input);
	
	// 3. Save
	return await this.repository.save(updated);
}
```

### Pattern 5: Route Handler

```typescript
blogRouter.openapi(routeDefinition, async (c) => {
	// 1. Extract validated data
	const body = c.req.valid("json");
	const params = c.req.valid("param");
	
	// 2. Execute command/query
	const command = new SomeCommand();
	const result = await command.execute(params.id, body);
	
	// 3. Map and return
	return c.json(Mapper.toJson(result), 200);
});
```

---

## Glossary

- **Entity**: Domain model with business logic
- **DTO**: Data Transfer Object for API validation
- **Mapper**: Transforms data between layers
- **Repository**: Data access layer
- **Query**: Read operation (CQRS)
- **Command**: Write operation (CQRS)
- **CQRS**: Command Query Responsibility Segregation
- **Drizzle**: TypeScript ORM
- **Zod**: Schema validation library
- **Hono**: Web framework

---

## Need Help?

If you're stuck:
1. Look at the blog feature as reference
2. Check this guide for the specific file type
3. Review the test files for examples
4. Ask a senior developer for code review

---

## Next Steps

After reading this guide:
1. Review the blog feature code
2. Try creating a simple feature (e.g., tags)
3. Write tests for your feature
4. Submit for code review

Good luck! 🚀
