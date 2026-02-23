# Incremental Sync

The sync system keeps indexed projects up-to-date by detecting changes since the last analysis and only enriching modified code.

## How It Works

```
Last Analyzed Commit ────► HEAD
          │                  │
          └──── git diff ────┘
                    │
                    ▼
         ┌───────────────────┐
         │  Delta Detection  │
         │                   │
         │  Added classes    │
         │  Updated classes  │
         │  Deleted classes  │
         │  Unchanged classes│
         └────────┬──────────┘
                  │
                  ▼
         ┌──────────────────┐
         │   Apply Changes  │
         │                  │
         │  Delete removed  │
         │  Persist changed │
         │  Enrich new/mod  │  ◄── Claude only for changes
         └──────────────────┘
```

## Sync Flow

1. **Clone** the full repository (no shallow clone, needed for diff)
2. **Compute git diff** between `project.lastCommitHash` and HEAD
3. **Re-parse all files** statically to build a fresh `ProjectGraph` (fast, no Claude)
4. **Classify changes:**
   - **Added** — New class files not in DB
   - **Updated** — Existing files with modifications
   - **Deleted** — Files removed from repository
   - **Unchanged** — Files with no diff
5. **Apply DB changes:**
   - Delete removed classes and their methods/parameters
   - Re-persist added and updated classes
6. **Claude enrichment** only for added + updated classes (cost optimization)
7. **Rebuild graph** and update project state to ANALYZED
8. **Update `lastCommitHash`** to HEAD

## Scheduling

Configured via cron expression:

```yaml
sync:
  enabled: ${SYNC_ENABLED:false}
  cron: ${SYNC_CRON:0 0 2 * * *}   # Default: 2:00 AM daily
```

The `ProjectSyncScheduler` runs at the configured interval:
- Fetches all projects with status `ANALYZED` or `ERROR`
- Skips projects currently in `ANALYZING` or `SYNCING` state
- Errors per-project don't block others

## Cost Optimization

The key benefit of incremental sync is that **Claude API calls are minimized**:

| Scenario | Claude Calls |
|----------|-------------|
| Full analysis (100 classes) | ~100 calls |
| Sync with 3 changed files | ~3 calls |
| Sync with no changes | 0 calls |

Static re-parsing (Phase 1) always runs for the full repo to ensure the dependency graph is accurate, but this is fast and free.

## State Transitions During Sync

```
ANALYZED ──► SYNCING ──► ANALYZED   (success)
                    └──► ERROR      (failure)
ERROR    ──► SYNCING ──► ANALYZED   (retry)
```

## Git Diff Detection

The `GitDiffResult` captures:
- List of added file paths
- List of modified file paths
- List of deleted file paths

Files are matched against known `SourceClass` records by their `sourceFile` field to determine which classes need re-processing.
