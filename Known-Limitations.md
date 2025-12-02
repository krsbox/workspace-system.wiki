# Known Limitations

## API & Automation Constraints

### GitHub API
- **Discussion Categories**: Cannot be created via REST or GraphQL API. Must use GitHub UI.
- **Workflow Files**: OAuth tokens cannot push workflow files (`.github/workflows/`). Use Personal Access Token (PAT) instead.
- **Rate Limiting**: GitHub API has rate limits (60 req/hr unauthenticated, 5,000 req/hr authenticated).

### Prevention System
- **Overhead Target**: < 5ms. Complex rules may exceed this; keep prevention checks lightweight.
- **Stateless Only**: Prevention rules cannot access database—use fast validation (regex, size limits, rate limits only).

### Database
- **Concurrent Access**: SQLite supports limited concurrent writes. For high-concurrency scenarios, migrate to PostgreSQL.
- **Single File**: Database is a single `workspace_knowledge.db` file; backup regularly.
- **Transaction Rollback**: Context manager auto-rolls back on error; manual transaction handling not recommended.

## System Architecture Constraints

### CLI Interface
- **Single Process**: `./ws` runs synchronously; long-running tasks may block.
- **No Real-time Updates**: Status is snapshot-based, not streaming.

### AI Team Coordination
- **Three Assistants**: System designed for exactly 3 AI agents (Copilot, Kiro, Gemini).
- **Manual Sync**: AI team updates require manual discussion threads or issue comments; no auto-sync.

### Git Workflow
- **SSH Keys Required**: SSH configuration needed for automated pushes (PAT alternative works but requires special scope).
- **Merge Commits**: PRs use `--no-ff` flag for explicit merge commits; rebase/squash available but not default.

## Performance & Scalability

### Current Metrics
- **Database Size**: ~14.8 MB (SQLite limit: 281 TB theoretical, ~2-10 GB practical).
- **Complexity Score**: Designed for LOW complexity (< 50); beyond 100 may degrade performance.
- **Active Tools**: System tested with 6 concurrent tools; untested beyond 10.

### Known Bottlenecks
- **Large Searches**: Full-text search on >100,000 KB index may be slow.
- **Bulk Operations**: Adding >1,000 todos in one batch may timeout.
- **Report Generation**: Quality gate report generation takes 2-5 seconds on complex codebases.

## Integration & Compatibility

### Python Version
- **Minimum**: Python 3.6
- **Tested**: Python 3.12.3
- **Untested**: Python 2.x, PyPy, Jython

### Dependencies
- **Core System**: Python stdlib only (no external deps for core subsystems).
- **Optional**: pytest, ruff, black, gh (GitHub CLI) for development/automation.

### GitHub Features
- **Discussions**: Requires explicit enable in repo settings; defaults to disabled.
- **Wiki**: Enabled by default; can be disabled in settings.
- **Actions**: Requires `.github/workflows/` files; some constraints with OAuth tokens.

## Workarounds & Solutions

### OAuth Token Limitations
**Problem**: Cannot push workflow files with OAuth token.
**Solution**: Use Personal Access Token (PAT) with `workflow` scope.

```bash
git push https://PAT@github.com/owner/repo.git main
```

### Discussion Category Creation
**Problem**: No API for creating categories.
**Solution**: Use GitHub UI → Settings → Discussions → Categories → New.

### High Database Concurrency
**Problem**: SQLite write contention.
**Solution**: Implement Write-Ahead Logging (WAL) mode or migrate to PostgreSQL.

```python
# Enable WAL mode
conn.execute("PRAGMA journal_mode=WAL;")
```

### Prevention System Performance
**Problem**: Rules checking takes > 5ms.
**Solution**: Profile with `timeit` and remove expensive operations; keep rules stateless.

```bash
python3 -c "import timeit; print(timeit.timeit('prevention_system.check_prevention_rules()', number=100))"
```

## Future Improvements

- [ ] Add streaming updates to CLI (WebSocket or polling)
- [ ] Migrate database to PostgreSQL for better concurrency
- [ ] Implement caching layer for expensive queries
- [ ] Add GraphQL API endpoint for internal use
- [ ] Support >3 AI assistants in coordination system
- [ ] Add real-time collaboration features

## Reporting Issues

Found a limitation not listed here? [Open an issue](https://github.com/krsbox/workspace-system/issues/new?template=bug_report.yml) or [start a discussion](https://github.com/krsbox/workspace-system/discussions).

