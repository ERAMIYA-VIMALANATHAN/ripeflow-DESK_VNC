# DeskVNC Project Memory - DEVELOPMENT_RULES.md

## Permanent Project Rules

### 1. Never Unnecessarily Modify Existing Functionality
- If it works, do not change it
- Bug fixes go in the specific module, no unrelated refactors
- New features should extend, not overwrite, existing behavior

### 2. Never Refactor Unrelated Modules
- Do not restructure crates that are not part of the feature being implemented
- Each crate has a specific responsibility; keep it focused
- Cross-cutting concerns (logging, error handling) should follow existing patterns

### 3. Preserve the Original Architecture
- Maintain the UI-agnostic design: `vnc-core` must NOT depend on Tauri
- Keep the invariant: whole framebuffers never cross IPC (dirty rects only)
- Preserve the `remote-core` contract types (SessionState, SessionEvent, etc.)
- Do not add Tauri dependencies to protocol crates

### 3. Reuse Existing Services Whenever Possible
- Before creating new services, check if existing ones can be extended
- `remote-core` types (`Rect`, `SessionState`, `SessionEvent`, `ClientCommand`) are shared intentionally
- `vnc-store` models (`HostProfile`, `StoredCredentials`) should be extended before creating new storage
- `ProtocolRegistry` in `AppState` is the entry point for new protocols

### 5. Avoid Duplicate Implementations
- Check existing crates before implementing a new protocol or feature
- If a feature exists in one protocol (VNC) and is needed in another (RDP/SSH), consider shared implementation in `remote-core` or `remote-pixel`
- The `rdp-codecs/` and `vnc-core/src/encodings/` both exist; prefer extending shared infrastructure where possible

### 6. Maintain Security and Privacy
- All crates parsing remote bytes MUST declare `#![forbid(unsafe_code)]`
- Credentials never written to SQLite until server proves them
- TOFU certificate pinning must be preserved for any new transport
- Discovery inputs treated as hostile; bounds-checked parsing only
- Clipboard and file transfers validated before use
- No `as any`, `@ts-ignore`, or `@ts-expect-error` suppressions

### 7. Test Every Implemented Feature
- Run `cargo test -p vnc-core` (or relevant crate) after any change
- Run `npx tsc --noEmit` to verify TypeScript compatibility
- Run `cargo clippy -D warnings` on affected crates
- Add tests for new decoder cases, parser edge cases, or credential flows
- Bug fixes should come with a test that fails before the fix

### 8. Never Claim Success Without Verification
- All changes must compile: `cargo check --all` or per-crate
- All existing tests must still pass
- Frontend type-check must pass: `npx tsc --noEmit`
- Manual verification via `cargo tauri dev` for integration
- Document verification results in TESTING_LOG.md

### 9. Document Every Completed Task
- Update TASK_TRACKER.md when a task is completed
- Record details in DECISION_LOG.md for technical decisions
- Update FEATURE_HISTORY.md for new features
- Update CURRENT_STATUS.md with latest project state
- Preserve records; never erase historical task entries

### 10. Do Not Overwrite Existing User Work
- Never modify user data, saved hosts, credential stores, or database entries without explicit purpose
- If database schema changes are needed, document in DECISION_LOG.md with migration plan
- Preserve existing user configurations across updates
- Git history must not be destroyed without reason

### 11. Ask for Approval Before Making Changes Outside the Requested Scope
- If a task seems to require changes beyond its stated scope, ask for clarification
- Do not silently extend the scope of a task
- When in doubt, create a follow-up task rather than broadening the current one
- All scope changes should be recorded in DECISION_LOG.md

## Code Style Rules (from CONTRIBUTING.md)

### Rust Style
- `cargo fmt` for formatting - no hand formatting
- Clippy with `-D warnings` on library crates - fix the lint, don't allow it
- No em dashes or en dashes in code, comments, or commit messages
- Use plain hyphens for numeric ranges
- Comments should say *why*, not restate *what*
- Keep parsers boring - see SECURITY.md notes for reviewers before touching decoders

### TypeScript Style
- No `as any`, `@ts-ignore`, or `@ts-expect-error` 
- Pure-prose changes do not get new tests (only consumer of parsed values)
- Test machine-consumed values only (parsed fields, sentinel tokens, shipped-copy equality)

### Protocol Security
- Every read from wire buffer is bounds checked
- Name decoding: anything outside printable ASCII replaced
- Compression pointers: only point strictly backwards, capped
- Rectangle bounds validated against framebuffer before write
- Panics from network input = security bugs

## Memory and Documentation Rules

### 12. Memory Files Are Source of Truth
- `PROJECT_MEMORY/MASTER_CONTEXT.md` must be read first in new sessions
- `PROJECT_MEMORY/CURRENT_STATUS.md` must always represent latest state
- `PROJECT_MEMORY/TASK_TRACKER.md` tracks completed/pending tasks
- All memory files update after every task (Phases 3-4 of this project)

### 13. Document Every Decision
- Record in `DECISION_LOG.md` with date, reason, alternatives, consequences
- Never silently reverse earlier architectural decisions
- If a decision must change, document the correction

### 14. Preserve Git History
- Do not destroy original repository history
- Git init only if project is not already a Git repo
- Original remote preserved as `upstream` if appropriate
- New remote configured as `origin`
- Include project memory files in version control

### 15. Include Memory Files in Version Control
- `PROJECT_MEMORY/` directory tracked in Git
- Initial commit includes all memory file templates
- Subsequent commits update memory files as project evolves
- .gitignore respects existing patterns; memory files are NOT ignored

## Violation Consequences

Repeated or serious violations of these rules will be reported and may require:
- Reversion of changes
- Documentation of the violation in ERROR_LOG.md
- Discussion before proceeding with related work
- Potential pause in development until resolution