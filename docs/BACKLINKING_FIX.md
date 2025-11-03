# Backlinking Fix - Added TOC Context

## 🔍 Problem Identified

You experienced this output:
```
🔗 Analyzing content for backlink opportunities (1 similar blogs)...
No suitable backlink placements found
```

### Root Cause
The AI agent found a similar blog but couldn't inject backlinks because it had **insufficient context** about what the similar blog was about.

**What the AI saw before:**
```
Similar Blog:
  Title: "Some Blog Title"
  Slug: some-slug
  Similarity: 85%
  Description: No description available  ← No context!
  Keywords: None                         ← No context!
```

The AI only had the **title** to work with, which wasn't enough to confidently determine:
- If the link is genuinely relevant
- Where to place it in the content
- What anchor text to use
- How to write a contextual sentence

---

## ✅ Solution Implemented

### Added TOC Context to Similar Blogs

Now the AI sees **much more information**:

```
Similar Blog:
  Title: "React Hooks Complete Guide"
  Slug: react-hooks-guide
  Similarity: 85%
  Description: No description available
  Keywords: None
  Table of Contents:        ← NEW! Rich context!
    - Introduction
    - useState Hook
      - Basic Usage
      - Advanced Patterns
    - useEffect Hook
      - Side Effects
      - Cleanup Functions
    - Custom Hooks
```

With the TOC, the AI can:
1. **Understand what the similar blog covers** (useState, useEffect, Custom Hooks)
2. **Match topics to current content** (if current blog mentions hooks, link to similar blog)
3. **Create specific anchor text** (e.g., "useState patterns" instead of generic "this article")
4. **Write relevant contextual sentences** that explain why the link adds value

---

## 🔧 Changes Made

### 1. Updated SimilarBlog Type
**File:** `apps/server/src/features/blog/service/similarity.service.ts`

Added `toc` field:
```typescript
export type SimilarBlog = {
  id: string;
  slug: string;
  title: string;
  seo: SEO | null;
  toc: TOC[] | null;        // ← NEW
  similarity: number;
};
```

### 2. Updated Database Query
**File:** `apps/server/src/features/blog/service/similarity.service.ts`

Now fetches TOC:
```sql
SELECT 
  id, slug, title, seo, 
  toc,  -- ← NEW
  1 - (embedding <=> $embedding) as similarity
FROM blogs
WHERE embedding IS NOT NULL
```

### 3. Updated Backlinking Agent
**File:** `apps/server/src/features/blog/agents/backlink-injector.agent.ts`

Now displays TOC structure in the prompt:
```typescript
const formatTOC = (toc) => {
  // Recursively format TOC with indentation
  // Shows hierarchical structure
};

// Now shown to AI:
Table of Contents:
  - Section 1
    - Subsection 1.1
    - Subsection 1.2
  - Section 2
```

---

## 📊 Expected Results

### Before Fix
```
🔗 Analyzing content for backlink opportunities (1 similar blogs)...
No suitable backlink placements found  ← AI had no context
```

### After Fix
```
🔗 Analyzing content for backlink opportunities (1 similar blogs)...
✅ Found 2 backlink placements      ← AI has TOC context!
✅ Backlinks injected successfully
```

**Example backlink output:**
```markdown
For developers looking to understand state management patterns, 
[React Hooks best practices](https://blog.kovench.com/react-hooks-guide) 
covers useState and useEffect in detail.
```

---

## 🎯 Why This Works Better

### Before (Title Only)
```
AI sees: "React Hooks Complete Guide"
AI thinks: "Hmm, not sure what this covers. Better not link."
Result: No backlinks
```

### After (Title + TOC)
```
AI sees: 
  Title: "React Hooks Complete Guide"
  TOC: useState, useEffect, Custom Hooks, Best Practices
AI thinks: "Perfect! Current blog mentions useState. I can link to this!"
Result: Natural backlink added
```

The TOC provides **rich semantic context** about:
- What topics are covered
- How in-depth the coverage is
- The structure and organization
- Specific subtopics addressed

---

## 🚀 Testing the Fix

### Test by Generating a New Blog

1. Generate a new blog about a topic related to your existing blog
2. Watch the logs for:
   ```
   🔍 Searching for similar blogs...
   ✅ Found X similar blogs:
      - Blog Title (similarity: XX%)
   
   🔗 Analyzing content for backlink opportunities (X similar blogs)...
   ✅ Found X backlink placements    ← Should find placements now!
   ✅ Backlinks injected successfully
   ```

3. Check the generated markdown content for backlinks like:
   ```markdown
   [descriptive anchor text](https://blog.kovench.com/blog-slug)
   ```

---

## 🔍 Debugging Tips

### If still no backlinks found:

**Check 1: Are the blogs actually related?**
```sql
-- Check what blogs exist with embeddings
SELECT id, title, toc FROM blogs WHERE embedding IS NOT NULL;
```

**Check 2: What's the similarity score?**
```
🔍 Searching for similar blogs...
✅ Found 1 similar blogs:
   - Blog Title (similarity: XX%)  ← Should be >70%
```

If similarity is low (< 70%), the blogs might not be related enough.

**Check 3: Lower the threshold**
In `generate-blog.command.ts`:
```typescript
.addStep(new FindSimilarBlogsStep(5, 0.6))  // Try 0.6 or 0.5
```

---

## ✅ Summary

**Problem:** AI couldn't determine relevance with title only  
**Solution:** Added TOC context to similar blogs  
**Result:** AI can now intelligently place backlinks  

**Next time you generate a blog, the AI will have full context (title + TOC structure) to make smart backlinking decisions!** 🎉

---

## 📝 Files Modified

1. `apps/server/src/features/blog/service/similarity.service.ts` - Added TOC to SimilarBlog type and query
2. `apps/server/src/features/blog/agents/backlink-injector.agent.ts` - Display TOC in prompt

**No breaking changes** - Fully backward compatible!
