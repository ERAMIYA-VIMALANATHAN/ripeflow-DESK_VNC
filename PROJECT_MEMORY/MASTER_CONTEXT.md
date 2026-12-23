# DeskVNC Project Memory - MASTER_CONTEXT.md

## Original Repository Information

- **Original Repository**: https://github.com/psmux/DeskVNC.git
- **Cloned At**: Wed Dec 23 2026
- **Current Version**: 0.37.9 (per CHANGELOG)
- **License**: Dual MIT OR Apache-2.0
- **Project Status**: Pre-1.0, under active development

## Project Purpose

DeskVNC is a native, open-source remote desktop client for Windows, macOS, and Linux that supports three protocols (VNC, RDP, SSH) in a single application. It is built with Rust and Tauri 2, featuring an optional AI agent control plane (`dvv`) that allows an AI agent to observe and act on remote machines with nothing installed on the remote target.

**Key objectives**:
- Unify VNC, RDP, and SSH protocol support in one native client
- Provide optional AI agent control plane for automated desktop interaction
- Store credentials in OS keychain with encrypted file fallback
- Enable cross-platform remote desktop access (Windows, macOS, Linux, Android, iOS)
- Maintain UI-agnostic protocol cores that can outlive frontend choices

## Complete Technology Stack

| Layer | Technology |
|---|---|
| **Runtime** | Rust 1.95+, Tauri 2, Node 22+, npm |
| **Frontend** | React, TypeScript, Tailwind v4, Vite, WebGL2 |
| **Backend** | Rust with modular protocol crates |
| **Protocol Cores** | vnc-core, rdp-core, ssh-core, vnc-transport, vnc-discovery |
| **Storage** | SQLite (host profiles), OS Keychain/Credential Manager/Secret Service, encrypted XChaCha20-Poly1305 fallback |
| **IPC** | Tauri commands with binary framebuffer channel (dirty rects over WebGL2) |
| **Agent Plane** | `dvv` MCP server, stdio/HTTP transports |
| **Build Tools** | cargo-tauri, vite, npm scripts |

## Overall Application Architecture

```
DeskVNC/
├── crates/                    # 50+ Rust crates
│   ├── vnc-core/             # RFB protocol, encodings, security, input, clipboard, session
│   ├── vnc-transport/        # TCP, TLS with trust-on-first-use pinning
│   ├── vnc-discovery/        # mDNS, subnet scan, banner fingerprint, WoL
│   ├── vnc-store/            # SQLite host profiles, keychain credentials, thumbnails
│   ├── vnc-files/            # SFTP file transfer and SSH tunnelling (russh)
│   ├── vnc-input-capture/    # Platform global input capture (platform APIs)
│   ├── rdp-core/             # RDP session, connection state machine, channels
│   ├── rdp-codecs/           # RDP bitmap decoders (pure functions)
│   ├── rdp-auth/             # CredSSP, SPNEGO, NTLMv2 (pure state machines)
│   ├── ssh-core/             # SSH terminal, PTY, command execution
│   ├── ssh-transport/        # SSH tunnel implementation (russh)
│   ├── boundary-*/           # Boundary protocol components
│   ├── agent-*/              # AI agent control plane components
│   ├── remote-core/          # Protocol-agnostic session contract
│   └── remote-pixel/         # Pixel format conversion, no dependencies
├── src-tauri/                # Tauri 2 shell
│   ├── src/                  # Rust source for Tauri commands (~80 commands)
│   ├── IPC_CONTRACT.md       # Exact contract of every command + JS signature
│   ├── tauri.conf.json       # Tauri configuration
│   └── build.rs              # Build script (raise open file limit)
├── ui/                       # React + TypeScript frontend
│   ├── src/                  # React components, hooks, lib (~80 components)
│   ├── state/                # React contexts (Hosts, Sessions, Agent, etc.)
│   ├── components/           # 80+ UI components
│   └── lib/                  # Utility functions
├── docs/                     # Documentation
│   ├── ARCHITECTURE.md       # Detailed technical reference
│   ├── INSTALL.md            # Installation and build instructions
│   └── AGENTS.md             # MCP agent control plane documentation
└── CHANGELOG.md              # Release history (keepachangelog format)
```

### Key Architectural Invariants

1. **`vnc-core` does NOT depend on Tauri** - UI agnostic, so frontend can be replaced without touching protocol code
2. **Whole framebuffers never cross IPC** - travel as binary dirty-rect messages + cursor, uploaded into single WebGL2 texture
3. **`remote-core` contract** shared between VNC and RDP (SessionState, SessionEvent, SessionStats, etc.)
4. **Every crate parsing remote bytes** declares `#![forbid(unsafe_code)]` (except `vnc-input-capture`)
5. **No `as any`, `@ts-ignore`, or `@ts-expect-error`** suppressions allowed
6. **Credentials never written to SQLite** until server proves them

## Frontend Architecture

**Framework**: React 18+ with TypeScript, Vite build, TanStack Router patterns

**State Management Contexts**:
- `HostsContext` - Library of saved hosts, groups, tags, connection history
- `SessionsContext` - Live session registry, session facts, thumbnail policy
- `DiscoveryContext` - mDNS browse and subnet scan state (process-wide, one each)
- `AgentActivityContext` - Whether an AI agent is currently driving a machine
- `TabsContext` - Tab/panes layout management (split view, grid arrangement)
- `SettingsContext` - Application preferences (language, fullscreen, toolbar)
- `ToastContext` - Toaster management

**Main Components** (80+):
- `App.tsx` - Root component deciding between onboarding, library, or session window
- `MainShell` - Tabbed interface with library pane and split view panes
- `Library` - Host list with thumbnails, search, filter, group/tag management
- `Session` - Individual remote desktop session window with toolbar
- `AgentWall` - Strip showing machines currently being driven by AI agents
- `AgentRequests` - Corner panel for agent connection requests
- `GetHelp.tsx` - Support session management (unattended access, permissions)
- `SessionToolbar` - Floating toolbar with quality, scaling, clipboard, file transfer, terminal
- `HostDialog` - Host editor for adding/connecting machines
- `QuickConnect` - Address bar for ad-hoc connections

**Routing/Navigation**:
- Library window (tabbed browser of saved hosts)
- Session windows (one per machine, or tabbed in main window)
- Support session windows (for unattended access, approval prompts)
- Agent-driven sessions (with "agent driving" badge)

**IPC Communication**:
- Tauri commands (`invoke()`) for all shell ↔ webview communication
- Binary framebuffer channel (`FRAME_FORMAT.md`): dirty rect messages + cursor, uploaded to single WebGL2 texture
- `onEvent` channel in `connect_session` for real-time framebuffer/cursor streaming
- Credentials never cross IPC boundary (loaded in Rust, never sent to webview)

## Backend Architecture

**Protocol Independence**: The shell (`src-tauri/src/state.rs`) uses a `ProtocolRegistry` that can spawn any `ProtocolDriver`. Currently four protocols are registered:

1. **Boundary** (`boundary_driver::BoundaryDriver`) - Relay-based encrypted connections
2. **VNC** (`VncDriver::new()`) - RFB protocol over TLS with TOFU pinning
3. **RDP** (`RdpDriver::new()`) - Remote Desktop Protocol
4. **SSH** (`SshDriver::new(host_keys)`) - Terminal, SFTP, tunnels

**Session Management** (AppState in state.rs):
- `sessions: Arc<Mutex<HashMap<String, SessionEntry>>>` - Live session registry
- Each `SessionEntry` has `SessionHandle` (command sender, cancel token), window label, profile info, thumbnail policy, facts
- `ProtocolRegistry` dispatches `connect_session` to the appropriate driver based on protocol kind
- Discovery state (one mDNS browse + one subnet scan process-wide)

**Credential Storage** (vnc-store):
- OS keychain: Keychain Services (macOS), Credential Manager (Windows), Secret Service (Linux)
- Encrypted-file fallback: XChaCha20-Poly1305 under Argon2id-derived key
- Password managers: Bitwarden opt-in via credential providers
- **Security invariant**: Passwords never written to SQLite; test asserts this

**Tauri Commands** (80+ commands in `src-tauri/src/commands/`):
- Hosts management (list, save, delete, groups, tags)
- Session management (connect, disconnect, send input, quality, resize)
- Credential management (save, unlock, password managers, Bitwarden)
- Discovery (mDNS browse, subnet scan, deep probe, Wake-on-LAN)
- Support/Unattended access (permissions, code services, pairing)
- File transfer (SFTP sidecar with dual-pane browser)
- Remote shells (SSH terminal with PTY)
- Agent plane (dvv status, take wheel, requests)
- Updates (GitHub Releases check)

**Tunnel Architecture**:
- SSH tunnels encrypt VNC/RDP traffic via `direct-tcpip` channel
- Per-host tunnel config: `{ enabled, host, port, user, auth, keyPath }`
- Tunnel gateway distinguishes between tunnel's own machine and external gateway
- No local port forwarding: channel is the session's byte stream

## Database and Storage Architecture

**SQLite Database** (`vnc-store`):
- `hosts` table - Saved VNC/RDP/SSH host profiles with all settings
- `host_tags` table - Tag assignments per host
- `host_groups` table - Group hierarchy
- `credentials` table - Saved passwords (VNC, RDP, SSH), linked vault items
- `stored_credentials` table - Credential profiles (password/ssh-key kind, vault refs)
- `history` table - Connection history
- `thumbnails` table - Live preview images (PNG bytes)
- KV table for runtime settings (probe_other_services, probe_rdp, probe_boundary, etc.)

**Keychain Integration**:
- macOS: Keychain Services with item-level access groups
- Windows: Credential Manager (DPAPI-protected)
- Linux: Secret Service (D-Bus, libsecret)
- Encrypted file fallback: XChaCha20-Poly1305 under Argon2id-derived key, used when keyring is locked or headless

**Security Model**:
- Credentials never stored in clear text in SQLite
- TOFU (Trust-on-First-Use) certificate pins stored per (host, port)
- Secret never written until server proves it works
- Password managers: secrets fetched at connect time only

## Existing Functionality

| Feature | Implementation Location |
|---|---|
| **VNC Protocol** | `crates/vnc-core/` - RFB handshake, all encodings, security auth, clipboard, session management, reconnect |
| **RDP Protocol** | `crates/rdp-core/`, `crates/rdp-codecs/`, `crates/rdp-auth/` - NLA, codecs, security state machines |
| **SSH Protocol** | `crates/ssh-core/`, `crates/ssh-transport/` - PTY terminal, SFTP, tunnels, host key verification |
| **Boundary** | Multiple `boundary-*` crates - relay, code service, unattended access |
| **mDNS Discovery** | `crates/vnc-discovery/` - `_rfb._tcp`, `_ard._tcp`, `_boundary._udp` browsing |
| **Subnet Scan** | `crates/vnc-discovery/` - Rate-limited, banner fingerprinting, private range limits |
| **Wake-on-LAN** | `crates/vnc-discovery/` - Magic packet sending |
| **Clipboard** | `crates/vnc-core/src/clipboard/` - Legacy + extended clipboard (UTF-8, RTF, HTML) |
| **File Transfer (SFTP)** | `crates/vnc-files/` - russh-based, dual-pane browser, drag-and-drop |
| **Terminal/SSH** | `crates/ssh-core/` - PTY allocation, command execution, WSL distro list |
| **Session Recording/Reconnect** | `crates/vnc-core/src/session/` - Backoff jitter, automatic reconnect, state preservation |
| **Thumbnails** | `crates/vnc-store/` + `src-tauri/src/thumbnail.rs` - PNG capture, SQLite storage |
| **AI Agent Plane (dvv)** | `crates/agent-*/` + `src-tauri/src/agent/` + `dvv` binary - MCP server, stdio/HTTP, fenced observations |
| **Password Managers** | `src-tauri/src/commands/providers.rs` + `crates/vnc-store/` - Bitwarden opt-in, vault integration |
| **TLS + TOFU** | `crates/vnc-transport/tls.rs` - rustls, certificate pinning, pin UI |
| **Global Input Capture** | `crates/vnc-input-capture/` - Platform: `SetWindowsHookExW` (Win), `CGEventTap` (macOS) |

## Development Objectives

- **Immediate**: Set up persistent project memory structure so future AI sessions can resume without re-explaining context
- **Short-term**: Document all modules, decide on feature integration points, verify build and test pipelines
- **Long-term**: Maintain the project as a self-documenting development workspace where an AI agent can resume from exactly where the previous session left off

## Current Development Phase

**Phase 1**: Create PROJECT_MEMORY directory structure and initial documentation files  
**Phase 2**: Define all memory files (MASTER_CONTEXT, PROJECT_ARCHITECTURE, DEVELOPMENT_RULES, CURRENT_STATUS, TASK_TRACKER, DECISION_LOG, ERROR_LOG, TESTING_LOG, FEATURE_HISTORY, NEXT_STEPS)  
**Phase 3**: Automatic memory update after every task  
**Phase 4**: Automatic resume after restart  
**Phase 5**: GitHub initialization and synchronization  
**Phase 6**: Memory reliability enforcement

## Important Dependencies

- **Rust 1.95 or newer** (1.100.1 installed)
- **Node 22 or newer** (v24.18.0 installed)
- **npm 11.16.0** (or compatible)
- **cargo-tauri** (v2.0.0 installed)
- **Tauri 2 system dependencies** (platform-specific: HarfBuzz, Protobuf, libssl, etc.)

## Repository History

- **Cloned from**: https://github.com/psmux/DeskVNC.git
- **Current branch**: main
- **Current version**: 0.37.9
- **Last release**: 10f194dc "Release 0.37.9"
- **Git history**: 5+ commits visible in CHANGELOG from Dec 2026
- **Original remote**: origin → https://github.com/psmux/DeskVNC.git