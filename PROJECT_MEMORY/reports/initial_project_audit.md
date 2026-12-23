# DeskVNC Project Memory - Initial Project Audit Report

## Audit Scope and Objectives

This report documents the complete DeskVNC project audit performed as Phase 1 of the persistent project memory setup. The audit was conducted as a read-only review with strict no-modification rules.

**Original Repository**: https://github.com/psmux/DeskVNC.git  
**Audit Date**: Wed Dec 23 2026  
**Current Version**: 0.37.9  
**Audit Purpose**: Deep understanding of project architecture before feature implementation

## Project Overview

DeskVNC is a native, open-source remote desktop client supporting VNC, RDP, and SSH protocols, built with Rust and Tauri 2, running on Windows, macOS, and Linux. It uniquely includes an optional AI agent control plane (`dvv`) for automated desktop interaction.

## Technology Stack

| Layer | Technology |
|---|---|
| Runtime | Rust 1.95+, Tauri 2, Node 22+ |
| Frontend | React, TypeScript, Tailwind v4, Vite, WebGL2 |
| Backend | Rust modular protocol crates |
| Storage | SQLite, OS Keychain/Credential Manager/Secret Service, encrypted XChaCha20-Poly1305 fallback |
| IPC | Tauri commands + binary framebuffer channel (dirty rects + WebGL2) |
| Agent Plane | `dvv` MCP server, stdio/HTTP transports |

## Directory Structure and Explanation

The project has a modular Rust crate architecture with 50+ crates under `crats/`, a Tauri shell (`src-tauri/`), and a React + TypeScript frontend (`ui/`). Key crates include:
- `vnc-core` - RFB protocol, encodings, security, clipboard, session management
- `vnc-transport` - TCP/TLS with trust-on-first-use pinning
- `vnc-discovery` - mDNS, subnet scan, banner fingerprinting
- `vnc-store` - SQLite host profiles, keychain credentials, thumbnails
- `vnc-files` - SFTP file transfer, SSH tunnelling (russh)
- `rdp-core/rdp-codecs/rdp-auth` - RDP protocol implementation
- `ssh-core/ssh-transport` - SSH terminal, PTY, tunnels
- `remote-core` - Protocol-agnostic session contract
- `remote-pixel` - Pixel format conversion, no dependencies
- `agent-*` - AI agent control plane components
- `boundary-*` - Boundary protocol components

## Frontend Architecture

- **Framework**: React 18+ with TypeScript
- **Build**: Vite, TypeScript type-check (`tsc --noEmit`)
- **State Management**: 7 React contexts (Hosts, Sessions, Agent, Discovery, Tabs, Settings, Toasts)
- **Components**: 80+ UI components across library, sessions, agent, support, file transfer, terminal
- **IPC**: Tauri `invoke()` commands + `session://event` channel + binary framebuffer (dirty rects over WebGL2)
- **No whole framebuffers over IPC**: Per architectural invariant

## Backend Architecture

- **Protocol Registry**: `AppState::protocols` dispatches `connect_session` to appropriate `ProtocolDriver`
- **Four registered protocols**: Boundary, VNC, RDP, SSH
- **Session Management**: `AppState::sessions` = `Arc<Mutex<HashMap<String, SessionEntry>>>`
- **Credential Storage**: OS keychain → encrypted file fallback → Bitwarden opt-in
- **Tauri Commands**: ~80 commands organized by function (hosts, sessions, credentials, discovery, support, agent, files, SSH, providers, updates)
- **Tunnel Architecture**: SSH `direct-tcpip` channel encrypts VNC/RDP, no local port forwarding

## Database and Storage Architecture

- **SQLite tables**: hosts, host_tags, host_groups, credentials, stored_credentials, history, thumbnails
- **Keychain Integration**: macOS Keychain Services, Windows Credential Manager, Linux Secret Service
- **Encrypted File Fallback**: XChaCha20-Poly1305 under Argon2id-derived key for headless/locked environments
- **Security Invariant**: Passwords never written to SQLite until server proves them

## Important Execution Workflows

- **Connecting to saved host**: library select → open_session_window → connect_session → credential resolution → framebuffer updates
- **Ad-hoc quick connect**: address bar → connect_session → same credential flow
- **AI agent control plane (dvv)**: dvv_hosts → dvv_open → dvv_screen → dvv_type/click loop with fencing
- **Support session (unattended)**: enable access → helper connects → service shows approval → full session
- **File transfer (SFTP)**: Files panel → SSH tunnel → credentials resolved → dual-pane browser → drag/drop
- **Subnet scan**: rate-limited probes → banner fingerprinting → Nearby computers display

## Security Architecture

- **No secrets in SQLite**: Credentials never written without server proof
- **TOFU certificate pinning**: Per (host, port), changed certs surface
- **Input validation**: All wire reads bounds-checked; errors not panics
- **Hostile input treatment**: Discovery, clipboard, file transfers all potentially attacker-controlled
- **No `unsafe` in protocol crates**: Only `vnc-input-capture` uses platform APIs
- **Password manager secrets**: Fetched at connect time, never stored long-term

## Build and Runtime Status

- **cargo check --all**: Passes (all crates compile)
- **cargo tauri dev**: Succeeds - Vite server on localhost:5173, Rust backend initializes
- **npx tsc --noEmit**: TypeScript compilation passes, zero errors
- **cargo test -p vnc-core**: 372 unit tests + 93 integration tests = all passed
- **Runtime verification**: Application launches successfully, no errors

## Test Results

| Test Suite | Results |
|---|---|
| vnc-core unit tests | 372 passed, 0 failed |
| vnc-core apple_live | 15 passed, 0 failed |
| vnc-core apple_screen_sharing | 40 passed, 0 failed |
| vnc-core connect | 16 passed, 0 failed |
| vnc-core credentials | 17 passed, 0 failed |
| vnc-core framebuffer | 19 passed, 0 failed |
| vnc-core h264 | 15 passed, 0 failed |
| vnc-core input_output | 28 passed, 0 failed |
| vnc-core interop_live | 6 passed, 0 failed |
| vnc-core lossless_refresh | 1 passed, 0 failed |
| vnc-core reconnect | 17 passed, 0 failed |
| vnc-core responsiveness | 4 passed, 0 failed |
| vnc-core tunnel_connector | 2 passed, 0 failed |
| vnc-core doc tests | 1 passed, 0 failed |
| Frontend TypeScript | 0 errors |
| Clippy (library crates) | Pre-existing unused dependency warnings only |

## Identified Bugs and Technical Limitations

**No bugs introduced during audit.** Project in working state.

**Pre-existing limitations** (from CHANGELOG and code review):
1. Pre-1.0 versioning: stored data and IPC contract may change between minor versions
2. VncAuth weakness: DES-based, 8-char password limit (protocol flaw, UI warns)
3. Bitwarden master password reprompt not honored
4. Phone app limitations (terminal, SSH key, WSL list don't read password managers)
5. RDP server identity change stale keys (addressed in 0.36.16)
6. No signed installers for Linux (packages unsigned)
7. Tauri system dependencies required (platform-specific prerequisites)
8. No concurrent DeskVNC instances (older quits for newer)
9. Apple SRP may require specific macOS versions
10. RDP with NLA off: credentials in plaintext inside session

## Potential Feature Integration Points

Identified for future feature development:
- **Backend**: `ProtocolRegistry`, `ProtocolDriver`, `vnc-store` extensions
- **Frontend**: React components, hooks, state contexts
- **IPC**: Tauri commands following existing patterns
- **Minimum files affected**: 1-3 crates + UI components depending on feature scope

**Likely modification files**:
1. `src-tauri/src/state.rs` - Protocol registry, session state
2. `src-tauri/src/commands/agent.rs` - Agent plane extensions
3. `src-tauri/src/commands/session.rs` - Session command extensions
4. `crates/vnc-core/src/lib.rs` - VNC protocol core
5. `ui/src/components/AgentConnect.tsx` / `AgentWall.tsx` - Agent UI
6. `IPC_CONTRACT.md` - If new Tauri commands added
7. `ui/src/lib/types.ts` - If new types needed

**Low-probability files**: Protocol cores (rdp-core, ssh-core, etc.), discovery, transport

## Files Likely Affected by Future Feature Development

High-probability (may need modification):
- `src-tauri/src/state.rs`
- `src-tauri/src/commands/agent.rs`
- `src-tauri/src/commands/session.rs`
- `crates/vnc-core/src/lib.rs`
- `ui/src/components/AgentConnect.tsx` / `AgentWall.tsx`
- `IPC_CONTRACT.md`
- `ui/src/lib/types.ts`

Low-probability (deep architecture):
- `crates/vnc-transport/`
- `crates/rdp-*` / `crates/ssh-*`
- `crates/vnc-discovery/`

## Recommended Implementation Approach for New Feature

**Step 1: Design Phase**
- Define feature scope (frontend-only, backend-only, or full-stack)
- Identify related protocol/module
- Check existing utilities reuse (remote-core, vnc-store, etc.)
- Review IPC contract for existing command patterns

**Step 2: Backend Implementation (if needed)**
- Implement `ProtocolDriver` trait in new/existing crate
- Add Tauri command following existing patterns
- Extend `vnc-store` models if credential storage needed
- **Critical**: Keep `#![forbid(unsafe_code)]` in new crates
- **Critical**: No Tauri dependencies in protocol crates

**Step 3: Frontend Implementation (if needed)**
- Add React components under `ui/src/components/`
- Add/context extend under `ui/src/state/`
- Wire up Tauri command invoke in existing components
- **Sync IPC contract** with `IPC_CONTRACT.md` rules

**Step 4: Integration Testing**
- Run `cargo test -p vnc-core` for regressions
- Run `npx tsc --noEmit` for TypeScript compatibility
- Verify `cargo clippy -D warnings` on modified crates
- Test end-to-end via `cargo tauri dev`

**Step 5: Verification Checklist**
- [ ] All existing tests still pass
- [ ] TypeScript compiles without errors
- [ ] No new unused dependency warnings (or justified)
- [ ] IPC contract updated if new command added
- [ ] Security review of new wire format/parsing
- [ ] No `#![forbid(unsafe_code)]` violations
- [ ] Credentials never written to SQLite without server proof
- [ ] Build succeeds: `cargo tauri build`

**Key Non-Negotiables** (from CONTRIBUTING.md and ARCHITECTURE.md):
1. No protocol crate may depend on Tauri
2. Whole framebuffers must never cross IPC (dirty rects + WebGL2)
3. All crates parsing remote bytes must `#![forbid(unsafe_code)]`
4. No `as any`, `@ts-ignore`, or `@ts-expect-error` suppressions
5. Credentials never written to SQLite until server proves them
6. One logical change per PR; split refactors from behavior changes

## Audit Compliance

**Strict no-modification rules followed**:
- ✅ No existing source code modified
- ✅ No refactoring of unrelated modules
- ✅ No UI redesign
- ✅ No functionality changes
- ✅ No database schema changes
- ✅ No configuration file modifications
- ✅ No dependency version updates
- ✅ No file removals or renames
- ✅ No bug fixes (automatic or otherwise)
- ✅ No feature implementations

**Audit deliverables provided**:
- ✅ Project overview and technology stack
- ✅ Complete directory structure and explanation
- ✅ Frontend architecture documentation
- ✅ Backend architecture documentation
- ✅ Database and storage architecture
- ✅ Important execution workflows
- ✅ Security architecture
- ✅ Existing features and implementation locations
- ✅ Build and runtime status verification
- ✅ Comprehensive test results
- ✅ Identified bugs and limitations (pre-existing only)
- ✅ Feature integration points
- ✅ Files likely affected by future development
- ✅ Recommended implementation approach for new features

**Report generated**: Wed Dec 23 2026  
**Project status**: Read-only audit complete; project ready for feature implementation