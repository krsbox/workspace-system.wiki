# Troubleshooting

## Common Issues & Solutions

### `./ws` Command Not Found
**Symptom**: `command not found: ./ws`

**Solutions**:
1. Ensure you're in the repository root:
   ```bash
   cd /media/sunil-kr/workspace/workspace-system
   ```
2. Check file is executable:
   ```bash
   ls -la ws
   chmod +x ws
   ```
3. Ensure `python3` is in PATH:
   ```bash
   which python3
   ```

### Tests Failing
**Symptom**: `pytest` reports failures or import errors

**Solutions**:
1. Run with verbose output:
   ```bash
   pytest -v tests/
   ```
2. Check Python version (minimum 3.6):
   ```bash
   python3 --version
   ```
3. Verify dependencies:
   ```bash
   python3 -m py_compile src/*.py
   ```
4. Clear cache:
   ```bash
   find . -type d -name __pycache__ -exec rm -r {} +
   ```

### Database Lock Error
**Symptom**: `sqlite3.OperationalError: database is locked`

**Cause**: Multiple processes accessing the same database file.

**Solutions**:
1. Kill blocking processes:
   ```bash
   lsof workspace_knowledge.db
   kill <PID>
   ```
2. Enable WAL mode for better concurrency:
   ```python
   import sqlite3
   conn = sqlite3.connect('workspace_knowledge.db')
   conn.execute("PRAGMA journal_mode=WAL;")
   conn.close()
   ```
3. Increase timeout:
   ```python
   conn = sqlite3.connect('workspace_knowledge.db', timeout=30.0)
   ```

### Git SSH Authentication Failed
**Symptom**: `Permission denied (publickey)` or `Could not read from remote repository`

**Solutions**:
1. Verify SSH key exists:
   ```bash
   ls -la ~/.ssh/id_ed25519
   ```
2. Add key to SSH agent:
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```
3. Test SSH connection:
   ```bash
   ssh -T git@github.com
   ```
4. Regenerate key if needed:
   ```bash
   ssh-keygen -t ed25519 -C "your-email@example.com" -f ~/.ssh/id_ed25519 -N ""
   ```

### Quality Check Fails
**Symptom**: `./ws check` returns FAIL status

**Solutions**:
1. Run individual checks:
   ```bash
   ./ws quality-gate
   ./ws prevention-check
   ./ws proactive-check
   ```
2. Review quality report:
   ```bash
   ./ws status  # Shows current scores
   ```
3. Fix highest-impact issues first
4. Re-run checks:
   ```bash
   ./ws check
   ```

### Prevention Rules Overhead > 5ms
**Symptom**: Prevention checks take longer than expected

**Solutions**:
1. Profile the system:
   ```bash
   python3 -c "import timeit; print(timeit.timeit('prevention_system.check_prevention_rules()', number=100) / 100)"
   ```
2. Identify expensive rules in `src/prevention_system.py`
3. Remove database queries (use only regex/size checks)
4. Optimize regex patterns
5. Cache results if applicable

### GitHub Push Fails with OAuth Token
**Symptom**: `refusing to allow an OAuth App to create or update workflow`

**Cause**: OAuth token lacks `workflow` scope; workflow files are protected.

**Solutions**:
1. Use Personal Access Token (PAT) instead:
   ```bash
   git remote set-url origin https://PAT@github.com/krsbox/workspace-system.git
   git push origin main
   ```
2. Or use SSH (recommended):
   ```bash
   git remote set-url origin git@github.com:krsbox/workspace-system.git
   git push origin main
   ```

### Discussion Categories Not Appearing
**Symptom**: No custom categories in Discussions tab

**Solutions**:
1. Verify Discussions are enabled:
   - Go to Settings → Features
   - Check "Discussions" is enabled
2. Create categories via UI:
   - Click Discussions tab
   - Click "Manage categories"
   - Add Q&A, Ideas, Announcements, AI Team
3. Categories appear after creation (may take ~1 minute)

### Wiki Home Page Not Displaying
**Symptom**: Wiki shows "Create the first page" message

**Solutions**:
1. Verify wiki is enabled:
   - Settings → Features → check "Wikis"
2. Check Home.md was pushed:
   ```bash
   cd /tmp/workspace-system-wiki
   git log -1 --oneline
   ```
3. Verify content:
   ```bash
   curl -sS https://raw.githubusercontent.com/wiki/krsbox/workspace-system/Home.md | head -20
   ```
4. If missing, re-push:
   ```bash
   git push origin HEAD
   ```

### Knowledge Base Search Returns No Results
**Symptom**: `./ws search <term>` finds nothing

**Solutions**:
1. Check entries exist:
   ```bash
   sqlite3 workspace_knowledge.db "SELECT COUNT(*) FROM knowledge;"
   ```
2. Search for partial terms:
   ```bash
   ./ws search "part of term"
   ```
3. Populate knowledge base:
   ```bash
   python3 src/populate_system.py
   ```
4. Verify tags (if searching by tag):
   ```bash
   sqlite3 workspace_knowledge.db "SELECT DISTINCT tags FROM knowledge LIMIT 5;"
   ```

### Pre-commit Checks Fail
**Symptom**: `git commit` fails on tests/linting/formatting

**Solutions**:
1. Run checks manually:
   ```bash
   pytest
   ruff check src/
   black --check src/
   ```
2. Auto-fix formatting:
   ```bash
   black src/
   ruff format src/
   ```
3. Fix failing tests:
   ```bash
   pytest -x  # Stop at first failure
   pytest -v tests/test_schema.py  # Run specific test
   ```
4. Skip checks (not recommended):
   ```bash
   git commit --no-verify
   ```

## Getting Help

- **Documentation**: [Wiki Home](https://github.com/krsbox/workspace-system/wiki)
- **FAQ**: [Read the FAQ](https://github.com/krsbox/workspace-system/wiki/FAQ)
- **Known Limitations**: [See Known Limitations](https://github.com/krsbox/workspace-system/wiki/Known-Limitations)
- **Ask a Question**: [GitHub Discussions Q&A](https://github.com/krsbox/workspace-system/discussions/categories/q-a)
- **Report a Bug**: [GitHub Issues](https://github.com/krsbox/workspace-system/issues/new?template=bug_report.yml)

