# Architecture Deep Dive

## System Overview

The Workspace Intelligence System is built on **prevention-first architecture** with 11 integrated subsystems, a unified CLI interface, and a single SQLite database as the source of truth.

**Core Design Principles:**
- ✅ **Prevention over recovery**: Block issues before they happen (< 5ms overhead)
- ✅ **Priority-based workflows**: Auto-prioritize work by impact
- ✅ **Self-improving**: Learn from failures and optimize continuously
- ✅ **Unified interface**: Single CLI entry point for all operations

---

## 11 Integrated Subsystems

### 1. Knowledge Base (`kb_manager.py`)
**Purpose**: Searchable, tagged knowledge entries with ranking by relevance.

**Key Features:**
- Full-text search across knowledge, wiki, todos, proposals
- Tag-based filtering and discovery
- Source tracking (wiki, discussions, tips, etc.)
- Relevance ranking

**Database**: `knowledge` table (14+ columns, FTS capable)

**Use Cases:**
- Search for known patterns
- Discover solutions to common problems
- Browse tagged reference material

---

### 2. Wiki & Todos (`workspace_manager.py`)
**Purpose**: Manage documentation and task tracking in unified system.

**Key Features:**
- Create/update wiki pages from CLI
- Todo CRUD with status and priority
- Bulk import from Markdown
- Wiki pages versioned in Git

**Database**: `todo`, `wiki_page` tables

**Use Cases:**
- Track daily todos
- Auto-prioritize by impact
- Convert proposals to todos
- Document decisions

---

### 3. Proposals (`proposal_system.py`)
**Purpose**: Feature proposals with auto-validation and conversion.

**Key Features:**
- Interactive proposal submission
- Auto-impact-score calculation
- Validation (effort, complexity checks)
- Auto-convert validated proposals to todos

**Database**: `proposal` table (with `converted_to_todo_id` FK)

**Validation Rules:**
- Title not empty
- Description > 10 chars
- Effort estimate reasonable
- No duplicate proposals

**Use Cases:**
- Submit feature ideas
- Get auto-feedback on feasibility
- Convert validated ideas to work items

---

### 4. Collaboration (`collab_system.py`)
**Purpose**: Multi-channel collaboration (Workspace Discussions, GitHub, Issues).

**Key Features:**
- Create discussions across 3 channels
- Assign discussions to AI assistants
- Track participants and resolution status
- Bridge human-AI coordination

**Database**: `discussion`, `user_profile` tables

**Channels:**
1. **Workspace Discussions** - Internal coordination
2. **GitHub Discussions** - Public ideas & Q&A
3. **GitHub Issues** - Bug reports & tasks

**Use Cases:**
- Coordinate AI team work
- Public feature requests
- Bug triage and resolution

---

### 5. Sessions (`session_manager.py`)
**Purpose**: Persistent context and memory across sessions.

**Key Features:**
- Store user context (JSON serialized)
- Retrieve last session state
- Track last actions
- Resume interrupted workflows

**Database**: `session` table (1 per user)

**Context Stored:**
- Variables and state
- Last executed command
- Pending tasks
- User preferences

**Use Cases:**
- Resume work after disconnect
- Context-aware suggestions
- Workflow continuity

---

### 6. Tools Management (`tools_manager.py`)
**Purpose**: Auto-discover, execute, and track tools.

**Key Features:**
- Auto-discovery of available tools
- Execute tools with parameter validation
- Track execution time and status
- Success/failure monitoring

**Database**: `tool_execution` (tracks all runs)

**Tool Types:**
- System tools (./ws commands)
- External tools (Git, pytest, ruff, etc.)
- Custom workflows

**Use Cases:**
- Automation of repetitive tasks
- Performance monitoring
- Success rate tracking

---

### 7. Code Review (`review_tools.py`)
**Purpose**: AI-assisted code quality assessment.

**Key Features:**
- File-level quality scoring
- Issue detection and suggestions
- Pattern recommendations
- Performance analysis

**Database**: `quality_metric` (scores tracked)

**Metrics:**
- Complexity (cyclomatic)
- Maintainability index
- Security issues
- Performance bottlenecks

**Use Cases:**
- Pre-commit code review
- Quality gate enforcement
- Continuous improvement feedback

---

### 8. Quality Gates (`quality_gate.py`)
**Purpose**: Automated quality assessment and pass/fail decisions.

**Key Features:**
- Multi-dimensional quality scoring
- Prevention rule validation
- Proactive checks (scalability, security)
- Grade assignment (A-F)

**Database**: `quality_metric` table

**Checks:**
1. **Code Quality** - Style, complexity, maintainability
2. **Test Coverage** - Unit tests, coverage % 
3. **Performance** - Overhead, bottlenecks
4. **Security** - Input validation, secrets
5. **Scalability** - Database queries, resource limits

**Grade Scale:**
- 🏆 A: 90-100 (excellent)
- 👍 B: 80-90 (good)
- 👌 C: 70-80 (acceptable)
- ⚠️ D: 60-70 (needs work)
- ❌ F: <60 (failing)

**Use Cases:**
- Pre-commit quality enforcement
- Progress dashboards
- Quality trend tracking

---

### 9. Prevention System (`prevention_system.py`)
**Purpose**: Lightweight proactive rules to prevent issues (< 5ms overhead).

**Key Features:**
- Stateless validation rules
- Size limits, rate limits, input validation
- Guardrails (hardcoded limits)
- Fast regex-only matching

**Prevention Rule Types:**
1. **Size Limit** - File/KB limits
2. **Rate Limit** - Operations/minute
3. **Input Validation** - Regex patterns
4. **Guardrails** - Hard limits

**Example Rules:**
- Max file size: 100 KB
- Max todos per batch: 1,000
- Max API calls: 100/minute
- Max complexity score: 200

**Constraints:**
- ⚡ Must complete in < 5ms
- 🔒 No database access
- 🚫 No I/O operations
- 📝 Regex only for validation

**Use Cases:**
- Pre-flight validation
- DoS prevention
- Resource protection

---

### 10. Maintenance (`maintenance_system.py`)
**Purpose**: Scheduled cleanup, optimization, and health checks.

**Key Features:**
- Scheduled maintenance tasks
- Database optimization (VACUUM)
- Log rotation
- Stale entry cleanup
- Health monitoring

**Maintenance Tasks:**
1. **Daily** - Log rotation, cache clear
2. **Weekly** - Database VACUUM, old entries cleanup
3. **Monthly** - Full health report, backup

**Metrics Monitored:**
- Database size growth
- Query performance
- Tool execution times
- Error rates

**Use Cases:**
- Keep system healthy
- Prevent performance degradation
- Regular backups

---

### 11. Analysis & Self-Improvement

#### `improvement_analyzer.py`
**Purpose**: Auto-generate improvement suggestions.

**Suggestions Generated:**
- Performance optimizations
- Maintainability improvements
- Security enhancements
- Scalability recommendations

#### `optimization_analyzer.py`
**Purpose**: Analyze system optimization opportunities.

**Optimizations Tracked:**
- Query performance
- Caching opportunities
- Parallel execution potential
- Resource allocation

---

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interface Layer                      │
│  Command Line (./ws) + GitHub Integration (Issues/PRs)      │
└─────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────┐
│                  Orchestration Layer                         │
│  workspace_cli.py (main router) + automation_manager.py     │
│  smart_workflow.py (multi-step workflows)                    │
└─────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────┐
│                    System Layer (11 Subsystems)              │
│  ┌─────────┬─────────┬──────────┬───────────┬────────────┐   │
│  │Knowledge│Wiki&    │Proposals │Collabs   │Sessions    │   │
│  │Base     │Todos    │          │          │            │   │
│  └─────────┴─────────┴──────────┴───────────┴────────────┘   │
│  ┌─────────┬─────────┬──────────┬───────────┬────────────┐   │
│  │Tools    │Reviews  │Quality   │Prevention │Maintenance│   │
│  │Mgmt     │         │Gates     │System     │           │   │
│  └─────────┴─────────┴──────────┴───────────┴────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │Analysis (Improvement & Optimization)                    │  │
│  └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                                │
│  db_utils.py (context manager) + schema.py (tables)         │
│  workspace_knowledge.db (SQLite, 30+ tables)                │
└─────────────────────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────────────────────┐
│            External Systems                                  │
│  GitHub (API, Actions, Wiki) + Git (SSH/HTTPS)             │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### Proposal to Todo Conversion Flow

```
1. User: ./ws propose "Add feature"
   ↓
2. CLI: proposal_system.submit_proposal()
   ↓
3. Validation: check title, effort, complexity
   ↓
4. DB: INSERT INTO proposal (status='submitted')
   ↓
5. Impact Calc: calculate_impact_score()
   ↓
6. Conversion: validate_and_convert()
   ↓
7. DB: INSERT INTO todo (priority auto-calculated)
   ↓
8. Output: "✓ Proposal #1 submitted → Todo #5"
```

### Quality Check Flow

```
1. Pre-commit hook: ./ws check
   ↓
2. Prevention Rules: quick stateless checks (< 5ms)
   ↓
3. Quality Gates: comprehensive scoring
   ↓
4. Reviews: code quality assessment
   ↓
5. DB: INSERT INTO quality_metric (grade)
   ↓
6. Decision: PASS/FAIL based on thresholds
```

### Knowledge Search Flow

```
1. User: ./ws search "prevention"
   ↓
2. KB Manager: search(query)
   ↓
3. DB Query: SELECT * FROM knowledge WHERE title LIKE ? OR content LIKE ?
   ↓
4. Ranking: sort by relevance score
   ↓
5. Output: top 10 results with snippets
```

---

## Key Design Decisions

### Single SQLite Database
**Why?** Simple, transactional, single source of truth.
**Tradeoff?** Limited concurrent writes (solved with WAL mode).
**Migration path?** PostgreSQL for enterprise scale.

### Context Manager for All DB Access
**Why?** Ensures automatic rollback on error, prevents resource leaks.
**Pattern:**
```python
with get_db() as conn:
    # Auto-commits on success, auto-rolls back on error
```

### Stateless Prevention Rules
**Why?** Keep overhead < 5ms, no performance impact.
**Types?** Size limits, rate limits, regex validation, guardrails only.

### Priority Auto-Calculation
**Why?** Humans often misjudge urgency; let system prioritize fairly.
**Method?** Impact score (0-100) → priority (🔴 Urgent to 🟢 Low).

### 3 AI Assistants
**Why?** Complementary strengths (Copilot code, Kiro review, Gemini reason).
**Coordination?** Via discussions and issues (human-readable).

---

## Performance Characteristics

### Speed Metrics
| Operation | Time | Threshold |
|-----------|------|-----------|
| Prevention rules | < 5ms | < 5ms |
| Quality gates | 2-5s | < 10s |
| Knowledge search | < 500ms | < 1s |
| Proposal validation | < 1s | < 5s |
| Tool execution | varies | tracked |

### Scalability Limits
- **Database**: ~2-10 GB practical limit (SQLite)
- **Todos**: 10,000+ manageable
- **Knowledge entries**: 100,000+ searchable
- **Concurrent users**: 1-3 (design for single user with AI assistants)
- **Active tools**: 6 tested, untested beyond 10

---

## Security & Reliability

### Input Validation
- All user inputs validated via prevention rules
- Regex-based validation for command arguments
- Size limits enforced

### Database Transactions
- All operations wrapped in transactions
- Auto-rollback on error
- Context manager enforces this pattern

### Error Handling
- Graceful degradation if external APIs unavailable
- Fallback to local KB if GitHub unreachable
- Tool execution failures don't crash system

### Backup & Recovery
- Database versioned in Git via `git_backup.py`
- Weekly manual backup recommended
- Point-in-time recovery possible

---

## Extension Points

### Adding a New Subsystem

1. Create module in `src/new_system.py`
2. Define database tables in `schema.py`
3. Add CLI commands to `workspace_cli.py`
4. Write tests in `tests/test_new_system.py`
5. Document in wiki

### Example: New "Metrics Dashboard"

```python
# src/metrics_dashboard.py
def get_system_metrics():
    with get_db() as conn:
        c = conn.cursor()
        # Query aggregated metrics
        return {"complexity": 31, "quality": 100, ...}

# In workspace_cli.py
elif cmd == "metrics":
    metrics = get_system_metrics()
    print(f"System Metrics: {metrics}")
```

---

## Integration Points

### GitHub API
- Auto-label issues
- Create/read discussions
- Trigger PR checks
- Update issue templates

### Git Operations
- Backup commits via `git_backup.py`
- Push documentation changes
- Version control for database snapshots

### External Tools
- pytest (testing)
- ruff (linting)
- black (formatting)
- gh CLI (GitHub interaction)

---

## Known Limitations

- ⚠️ **Concurrent writes**: SQLite limited; use WAL mode or PostgreSQL
- ⚠️ **No streaming**: All updates are snapshot-based
- ⚠️ **Single user**: Designed for one human + 3 AI assistants
- ⚠️ **No real-time sync**: Manual discussion/issue sync needed
- ⚠️ **Prevention overhead**: Must stay < 5ms (profile regularly)

---

## Future Improvements

- [ ] Real-time streaming updates via WebSocket
- [ ] PostgreSQL migration for enterprise scale
- [ ] Multi-user support with role-based access
- [ ] GraphQL API endpoint
- [ ] Browser-based dashboard
- [ ] Mobile app integration
- [ ] Natural language command interface

---

## References

- [System Overview](https://github.com/krsbox/workspace-system/wiki)
- [Database Schema](https://github.com/krsbox/workspace-system/wiki/Database-Schema)
- [Known Limitations](https://github.com/krsbox/workspace-system/wiki/Known-Limitations)
- [Troubleshooting](https://github.com/krsbox/workspace-system/wiki/Troubleshooting)

