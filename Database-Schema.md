# Database Schema

## Overview

The workspace intelligence system uses a single SQLite database (`workspace_knowledge.db`) as the source of truth. This page documents the schema, tables, relationships, and constraints.

**File**: `workspace_knowledge.db` (single file, ~14.8 MB)
**Type**: SQLite 3
**Location**: Repository root
**Backup**: Recommended weekly; versioned in Git (via `git_backup.py`)

---

## Core Tables

### `knowledge` (Knowledge Base)
Searchable entries with tags and metadata.

```sql
CREATE TABLE knowledge (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    tags TEXT,  -- comma-separated
    source TEXT,  -- wiki, todo, proposal, discussion, etc.
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(title, source)
);
```

**Columns**:
- `id`: Unique identifier
- `title`: Knowledge entry title (searchable)
- `content`: Full content (searchable)
- `tags`: Comma-separated tags for filtering
- `source`: Origin (wiki, todo, proposal, discussion)
- `created_at`: Creation timestamp
- `updated_at`: Last modification timestamp

**Indexes**:
- `idx_knowledge_title`: Full-text search on title
- `idx_knowledge_tags`: Tag-based filtering

---

### `todo` (Task Management)
Tasks with priority, status, and ownership.

```sql
CREATE TABLE todo (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    status TEXT DEFAULT 'open',  -- open, in-progress, completed, blocked
    priority TEXT DEFAULT 'medium',  -- low, medium, high, urgent
    owner TEXT,  -- user or AI assistant
    due_date DATE,
    impact_score INTEGER DEFAULT 50,  -- 0-100
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `status`: open, in-progress, completed, blocked
- `priority`: low, medium, high, urgent (auto-calculated from impact_score)
- `owner`: User name or AI assistant name
- `impact_score`: 0-100 (used for priority auto-calculation)

**Indexes**:
- `idx_todo_status`: Filter by status
- `idx_todo_priority`: Filter by priority
- `idx_todo_owner`: Filter by owner
- `idx_todo_due_date`: Sort by due date

---

### `proposal` (Feature Proposals)
Feature proposals with auto-validation and conversion to todos.

```sql
CREATE TABLE proposal (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    status TEXT DEFAULT 'submitted',  -- submitted, validated, converted, rejected
    impact_score INTEGER DEFAULT 50,
    effort_estimate INTEGER,  -- hours
    owner TEXT,
    converted_to_todo_id INTEGER,  -- references todo.id
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (converted_to_todo_id) REFERENCES todo(id)
);
```

**Columns**:
- `status`: submitted, validated, converted, rejected
- `impact_score`: Auto-calculated impact (0-100)
- `effort_estimate`: Estimated hours for implementation
- `converted_to_todo_id`: Links to corresponding todo if converted

---

### `session` (Session Management)
Persistent session context and memory.

```sql
CREATE TABLE session (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id TEXT NOT NULL,
    context TEXT,  -- JSON serialized context
    last_action TEXT,
    last_action_time TIMESTAMP,
    active BOOLEAN DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id)
);
```

**Columns**:
- `context`: JSON with session variables and state
- `last_action`: Last command executed
- `active`: Whether session is current

---

### `tool_execution` (Tool Tracking)
Tracks execution of tools and automations.

```sql
CREATE TABLE tool_execution (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tool_name TEXT NOT NULL,
    status TEXT DEFAULT 'running',  -- running, success, failed, timeout
    start_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    end_time TIMESTAMP,
    duration_ms INTEGER,  -- execution time in milliseconds
    output TEXT,  -- result or error message
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `status`: running, success, failed, timeout
- `duration_ms`: Execution time (used for performance monitoring)
- `output`: Result or error details

---

### `quality_metric` (Quality Tracking)
System quality scores and health metrics.

```sql
CREATE TABLE quality_metric (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    metric_name TEXT NOT NULL,
    metric_value REAL,  -- 0-100 score
    category TEXT,  -- code_quality, performance, security, etc.
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    details TEXT  -- JSON with breakdown
);
```

**Columns**:
- `metric_name`: Name of quality metric
- `metric_value`: Score 0-100
- `category`: Type of metric
- `details`: JSON with detailed breakdown

---

### `discussion` (Collaboration Tracking)
Internal discussion and collaboration records.

```sql
CREATE TABLE discussion (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    topic TEXT,  -- Q&A, Ideas, Announcements, AI Team
    participants TEXT,  -- comma-separated user list
    status TEXT DEFAULT 'open',  -- open, resolved, archived
    created_by TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `topic`: Q&A, Ideas, Announcements, AI Team
- `participants`: AI assistants and humans involved
- `status`: open, resolved, archived

---

### `user_profile` (User Management)
User and AI assistant profiles.

```sql
CREATE TABLE user_profile (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    email TEXT,
    role TEXT,  -- human, ai_assistant, admin
    ai_type TEXT,  -- copilot, kiro, gemini (if role=ai_assistant)
    active BOOLEAN DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `role`: human, ai_assistant, admin
- `ai_type`: copilot, kiro, gemini (only if role=ai_assistant)
- `active`: Whether user can access system

---

### `prevention_rule` (Prevention Rules)
Defined prevention rules and violation tracking.

```sql
CREATE TABLE prevention_rule (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    rule_name TEXT NOT NULL UNIQUE,
    description TEXT,
    rule_type TEXT,  -- size_limit, rate_limit, input_validation, guardrail
    parameters TEXT,  -- JSON with rule parameters
    enabled BOOLEAN DEFAULT 1,
    violations INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `rule_type`: size_limit, rate_limit, input_validation, guardrail
- `parameters`: JSON with rule-specific config
- `violations`: Count of times violated

---

### `git_backup` (Git Versioning)
Git commits and backup records.

```sql
CREATE TABLE git_backup (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    commit_sha TEXT NOT NULL UNIQUE,
    message TEXT,
    author TEXT,
    files_changed INTEGER,
    insertions INTEGER,
    deletions INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `commit_sha`: Git commit hash
- `files_changed`: Number of files modified
- `insertions/deletions`: Lines added/removed

---

### `improvement_suggestion` (Self-Improvement)
Auto-generated improvement suggestions.

```sql
CREATE TABLE improvement_suggestion (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    category TEXT,  -- performance, maintainability, security, scalability
    priority TEXT,  -- low, medium, high
    status TEXT DEFAULT 'suggested',  -- suggested, approved, implemented, rejected
    effort_hours INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    implemented_at TIMESTAMP
);
```

**Columns**:
- `category`: performance, maintainability, security, scalability
- `status`: suggested, approved, implemented, rejected
- `effort_hours`: Estimated effort

---

## Relationship Diagram

```
user_profile
    ├── session (1:1)
    ├── todo (1:N, owner)
    ├── proposal (1:N, owner)
    └── discussion (1:N, created_by)

proposal
    └── todo (1:1, converted_to_todo_id)

todo
    └── knowledge (N:N via tags)

tool_execution (N:1, tracks tools)

quality_metric (N:N, many metrics)

prevention_rule (N:N, many rules)

git_backup (N:N, many commits)

improvement_suggestion (N:N, many suggestions)
```

---

## Database Access Patterns

### Mandatory Context Manager
All database operations must use the context manager:

```python
from db_utils import get_db

with get_db() as conn:
    c = conn.cursor()
    c.execute("SELECT * FROM knowledge WHERE id = ?", (1,))
    results = c.fetchall()
    # Auto-commits on success, auto-rollbacks on error
```

### Query Examples

**Search knowledge base**:
```python
with get_db() as conn:
    c = conn.cursor()
    c.execute("SELECT * FROM knowledge WHERE title LIKE ? OR content LIKE ?", 
              ('%search%', '%search%'))
```

**Get all todos for a user**:
```python
with get_db() as conn:
    c = conn.cursor()
    c.execute("SELECT * FROM todo WHERE owner = ? AND status != 'completed' ORDER BY priority DESC", 
              (owner,))
```

**Track tool execution**:
```python
with get_db() as conn:
    c = conn.cursor()
    c.execute("INSERT INTO tool_execution (tool_name, status, output) VALUES (?, ?, ?)", 
              (tool_name, 'success', output))
```

---

## Performance Tuning

### WAL Mode (Write-Ahead Logging)
For better concurrency:

```python
with get_db() as conn:
    conn.execute("PRAGMA journal_mode=WAL;")
```

### Connection Pooling
For high-concurrency scenarios (future improvement):

```python
# Consider using https://github.com/shayneobrien/python-sqlite-pool
```

### Indexing Strategy
Current indexes optimize:
- Full-text search (knowledge entries)
- Status/priority filtering (todos)
- Tag-based searches
- Ownership queries

---

## Backup & Recovery

### Manual Backup
```bash
cp workspace_knowledge.db workspace_knowledge.db.backup
```

### Automated Backup
Via `git_backup.py`:
```bash
python3 src/git_backup.py
```

### Recovery
```bash
cp workspace_knowledge.db.backup workspace_knowledge.db
```

---

## Future Schema Changes

- [ ] Add text search (FTS5 full-text search index)
- [ ] Partition large tables by date
- [ ] Add caching table for expensive queries
- [ ] Migrate to PostgreSQL for scalability
- [ ] Add audit trail table for compliance

---

## Support

Questions about the schema? [Start a discussion](https://github.com/krsbox/workspace-system/discussions) or [open an issue](https://github.com/krsbox/workspace-system/issues).

