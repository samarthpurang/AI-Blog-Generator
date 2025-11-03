# Quick Start Guide - VSCode Terminal

## 🚀 Run These Commands in VSCode Terminal

### Step 1: Check if you have psql installed

Open VSCode terminal (Ctrl+` or Terminal → New Terminal) and run:

```powershell
psql --version
```

**If you don't have psql:**
- Download from: https://www.postgresql.org/download/windows/
- Or install via Chocolatey: `choco install postgresql`
- Or use pgAdmin GUI instead (see alternative below)

---

### Step 2: Install pgvector Extension

#### Option A: Using psql in VSCode Terminal

```powershell
# Set your DATABASE_URL (replace with your actual connection string)
$env:DATABASE_URL = "postgresql://username:password@host:port/database"

# Install pgvector extension
psql $env:DATABASE_URL -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

#### Option B: Using pgAdmin (If psql doesn't work)

1. Open pgAdmin
2. Navigate to your database
3. Right-click "Extensions" → Create → Extension
4. Select "vector" from dropdown
5. Click Save

---

### Step 3: Run the Migration Script

In VSCode terminal:

```powershell
# Navigate to server directory
cd apps/server

# Run the migration SQL file
psql $env:DATABASE_URL -f migrations/add-embeddings.sql
```

**Alternative if psql doesn't work:**
1. Open `apps/server/migrations/add-embeddings.sql` in VSCode
2. Copy all the SQL content
3. Open pgAdmin → Query Tool
4. Paste and execute

---

### Step 4: Sync Drizzle with Database

Still in `apps/server` directory:

```powershell
# Pull current schema from database
bun run db:pull
```

This tells Drizzle to accept the current database state.

---

### Step 5: Generate Embeddings for Existing Blogs

```powershell
# Run the backfill script
bun run scripts/generate-embeddings.ts
```

You should see:
```
🚀 Starting embedding generation for existing blogs...
📊 Found X blogs without embeddings
Processing: [Blog Title]...
✅ Generated embedding (1536 dimensions)
```

---

### Step 6: Test with a New Blog

Start your server and generate a new blog. Check the logs for:
- "🔍 Searching for similar blogs..."
- "✅ Found X similar blogs"
- "🔗 Analyzing content for backlink injection..."
- "✅ Found X backlink placements"
- "🧮 Generating embedding..."

---

## 🐛 Troubleshooting

### Issue: "psql is not recognized"

**Solution 1 - Add PostgreSQL to PATH:**
1. Find PostgreSQL bin directory (usually `C:\Program Files\PostgreSQL\15\bin`)
2. Add to Windows PATH environment variable
3. Restart VSCode

**Solution 2 - Use full path:**
```powershell
& "C:\Program Files\PostgreSQL\15\bin\psql.exe" $env:DATABASE_URL -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

**Solution 3 - Use pgAdmin GUI** (easier if psql is problematic)

---

### Issue: "extension 'vector' does not exist"

**Cause:** pgvector not installed on your PostgreSQL server

**Windows Solutions:**

1. **If using PostgreSQL installed locally:**
   - Download pgvector binary from: https://github.com/pgvector/pgvector/releases
   - Extract and copy files to PostgreSQL directory
   - Restart PostgreSQL service

2. **If using Docker:**
   ```powershell
   # Use pgvector-enabled image
   docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=password ankane/pgvector
   ```

3. **If using cloud/hosted PostgreSQL:**
   - Supabase: pgvector is pre-installed
   - Neon: Enable pgvector in dashboard
   - AWS RDS: Enable in parameter groups
   - Azure: Available in Flexible Server

---

### Issue: "cannot connect to database"

**Check your DATABASE_URL:**

```powershell
# Display current DATABASE_URL (without password for security)
echo $env:DATABASE_URL
```

Format should be:
```
postgresql://username:password@hostname:5432/database_name
```

**Or load from .env file:**
```powershell
# In apps/server directory
Get-Content .env | Where-Object { $_ -match 'DATABASE_URL' }
```

---

## ✅ Verification Commands

Run these to verify everything worked:

```powershell
# Check if pgvector is installed
psql $env:DATABASE_URL -c "SELECT * FROM pg_extension WHERE extname = 'vector';"

# Check if columns were added
psql $env:DATABASE_URL -c "SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'blogs' AND column_name IN ('embedding', 'embedding_text');"

# Check if index exists
psql $env:DATABASE_URL -c "SELECT indexname FROM pg_indexes WHERE tablename = 'blogs' AND indexname = 'blogs_embedding_idx';"

# Count blogs with embeddings
psql $env:DATABASE_URL -c "SELECT COUNT(*) as blogs_with_embeddings FROM blogs WHERE embedding IS NOT NULL;"
```

---

## 🎯 Expected Results

After running all steps:

✅ pgvector extension installed  
✅ `embedding` and `embedding_text` columns added  
✅ HNSW/IVFFlat index created  
✅ Drizzle schema synced  
✅ Existing blogs have embeddings  
✅ New blogs automatically get embeddings and backlinks  

---

## 💡 Pro Tip: Set DATABASE_URL Permanently

To avoid setting `$env:DATABASE_URL` every time:

1. Copy your DATABASE_URL from `.env` file
2. Add to PowerShell profile:
   ```powershell
   notepad $PROFILE
   ```
3. Add this line:
   ```powershell
   $env:DATABASE_URL = "your_database_url_here"
   ```
4. Save and restart terminal

---

## 🆘 Still Stuck?

If you're still having issues:

1. **Share the exact error** you're seeing
2. **Check PostgreSQL version**: `psql --version` (needs 11+)
3. **Try pgAdmin GUI** instead of psql
4. **Use the detailed guide**: See `docs/DATABASE_MIGRATION_FIX.md`

The system is ready - just needs the database migration! 🚀
