# DeskVNC Project Memory - PROJECT_ARCHITECTURE.md

## Frontend Architecture

### Framework and Build
- **React 18+** with **TypeScript**
- **Vite** as dev server and build tool (configured in `ui/vite.config.ts`)
- **Tailwind v4** for styling (configured in `ui/tailwind.config.ts`)
- **TypeScript** type-checking via `npx tsc --noEmit` (verified passing)
- **Vitest** for unit/integration tests (`ui/vitest.config.ts`)

### File Structure (`ui/src/`)
```
ui/src/
├── App.tsx                    # Root component, shell orchestration
├── main.tsx                   # Entry point, renders App
├── index.html                 # HTML template
├── lib/                       # Utility functions
│   ├── prefs.ts               # Preferences read/write (bool/int/string)
│   ├── tauri.ts               # Tauri invoke wrappers (safeInvoke, mustInvoke)
│   ├── util.ts                # Class name joining, other utils
│   ├── i18n.ts                # Internationalization (useT function)
│   ├── fullscreen.ts          # Fullscreen management
│   ├── contextMenu.ts         # Context menu suppressor
│   └── saveTabHost.ts         # Save tab host dialog logic
├── hooks/                     # Custom React hooks
│   ├── useSession.ts          # Session params reading from URL
│   ├── useFiles.ts            # File panel state management
│   ├── useGroupTagEditing.tsx # Group/tag editing state
│   ├── useHostDragSelect.tsx  # Host list drag-to-select
│   ├── useLivePreview.ts      # Live preview thumbnail state
│   ├── useAutoSaveNotice.ts   # Auto-save notice tracking
│   └── useFiles.test.ts / useSession.test.ts # Test files
├── i18n/                      # Internationalization
│   └── locales/               # Language catalog files
├── render/                    # Rendering-related code
├── screens/                   # Top-level screens
│   ├── About.tsx
│   ├── AgentConnect.tsx       # AI agent connection UI
│   ├── AgentRequestPanel.tsx  # Agent request panel
│   ├── AgentRequests.tsx      # Agent requests display
│   ├── AgentWall.tsx          # Machines being driven by agents
│   ├── AgentWall.test.ts      # Tests
│   ├── GetHelp.tsx            # Support/unattended access
│   ├── Library.tsx            # Host library browser
│   ├── Onboarding.tsx         # First-time onboarding
│   ├── Preferences.tsx        # Preferences dialog
│   ├── Session.tsx            # Session window component
│   ├── SplitView.tsx          # Split view layout
│   └── TabStrip.tsx           # Tab strip UI
├── state/                     # React contexts (global state)
│   ├── AgentActivityContext.tsx # Agent driving state
│   ├── DiscoveryContext.tsx   # mDNS/scan state
│   ├── HostsContext.tsx       # Saved hosts, groups, tags
│   ├── SessionsContext.tsx    # Live session registry
│   ├── SettingsContext.tsx    # Application preferences
│   ├── TabContext.tsx         # Tab/panes state
│   └── ToastContext.tsx       # Toaster state
├── components/                # 80+ UI components
│   ├── AgentConnect.tsx       # AI agent connection dialog
│   ├── AgentRequestPanel.tsx  # Individual agent request
│   ├── AgentRequests.tsx      # List of agent requests
│   ├── AgentWall.tsx          # Agent-driven machines strip
│   ├── AgentWall.test.ts      # Tests
│   ├── BoundaryConnect.tsx    # Boundary connection UI
│   ├── BoundaryProviderSetup.tsx # Boundary provider setup
│   ├── CertPrompt.tsx         # Certificate prompt
│   ├── CertPrompt.test.ts     # Tests
│   ├── CommandPalette.tsx     # Keyboard command palette
│   ├── CommandPalette.test.ts # Tests
│   ├── CredentialPrompt.tsx   # Password credential prompt
│   ├── CredentialPrompt.test.ts # Tests
│   ├── CredentialUnlock.tsx   # Credential unlock window
│   ├── CredentialUnlock.test.ts # Tests
│   ├── FilePanel.tsx          # SFTP file transfer browser
│   ├── FilePanel.test.ts      # Tests
│   ├── ForgetPassword.tsx     # Password reset UI
│   ├── GetHelp.tsx            # Get help / support sharing
│   ├── HostDialog.tsx         # Host editor (major file, ~12KB)
│   ├── HostDialog.*           # Various HostDialog test files
│   ├── HostTile.tsx           # Individual host tile in library
│   ├── icons.tsx              # SVG icons
│   ├── MacSessionPrompt.tsx   # macOS session choice prompt
│   ├── Pane.tsx               # Pane component
│   ├── PaneHeader.tsx         # Pane header
│   ├── PanePicker.tsx         # Pane layout picker
│   ├── PasswordSource.tsx     # Password source selection
│   ├── PasswordSource.test.ts # Tests
│   ├── QuickConnect.tsx       # Quick connect address bar
│   ├── QuickConnect.test.ts   # Tests
│   ├── SavedCredentials.tsx   # Saved credentials list
│   ├── SavedCredentials.test.ts # Tests
│   ├── ScanButton.tsx         # Network scan button
│   ├── ScanButton.test.ts     # Tests
│   ├── ScanNotice.tsx         # Scan progress notice
│   ├── SessionOverlays.tsx    # Session overlay UI
│   ├── SessionToolbar.test.ts # Tests
│   ├── SessionToolbar.tsx     # Session floating toolbar (~54KB, core UI)
│   ├── SshTerminal.tsx        # SSH terminal window
│   ├── SshHostKeyPrompt.tsx   # SSH host key verification
│   ├── SupportOverlay.tsx     # Support session overlay
│   ├── TabStrip.test.ts       # Tests
│   ├── TabStrip.tsx           # Tab strip UI
│   ├── ViewScrollbars.tsx     # Scrollbar visibility
│   └── primitives.tsx         # Primitive UI components
├── styles/                    # Style-related files
└── types/                     # TypeScript type augmentations
```

### Key Frontend Patterns

1. **Component Composition**: Sessions are composed from panes within tabs; split view arranges panes in grid layouts
2. **Context Providers**: All major state lives in React context providers at the root (`SettingsProvider`, `ToastProvider`, `HostsProvider`, `DiscoveryProvider`, `SessionsProvider`, `AgentActivityProvider`, `TabsProvider`)
3. **Event Routing**: Tauri commands invoked via `invoke()` from frontend; `safeListen<>{}` for custom events (`menu://action`, `session://event`)
4. **Binary Framebuffer**: Frame updates arrive as `ArrayBuffer` dirty rects via `send_input`/`capture_thumbnail` commands; uploaded to WebGL2 texture in the session renderer
5. **No Whole Framebuffers Over IPC**: Per ARCHITECTURE.md invariant - only dirty rects travel the channel
6. **Fenced Observations for Agent Plane**: Agent observations carry geometry generation to prevent stale-click issues

### Session Workflow

1. User selects host from library → `HostsProvider` provides host list
2. Double-click or `connect_session` → `open_session_window` generates session window
3. Session window reads URL params (`profileId`, `address`, `port`, `protocol`)
4. `connect_session` command dispatches to `ProtocolRegistry` in Rust
5. Credentials resolved in Rust (keychain → encrypted file → prompt), never sent to webview
6. Session state transitions: `Idle` → `Negotiating` → `Connected`
7. Framebuffer updates arrive as binary dirty rect messages
8. Session toolbar provides quality, scaling, clipboard, file transfer, terminal controls
9. Disconnect via `disconnect_session` or window close

### Agent Plane Workflow

1. Person enables "AI Agents" panel and registers `dvv`
2. Agent calls `dvv_hosts` → app finds saved machines
3. Agent calls `dvv_open{"hostId": "..."}` → `dvv_open` command acquires connection
4. Agent calls `dvv_screen{...}` → receives observation (screenshot geometry + state)
5. Agent calls `dvv_type`/`dvv_click` → `send_input` command
6. Loop: observe → decide → act (with fencing for geometry generation)
7. Person can take wheel at any time (click into pane releases agent inputs)

### Support/Unattended Access Workflow

1. Person enables unattended access in DeskVNC Support
2. Helper connects with code or invitation
3. Service shows approval window to person at remote computer
4. Once approved: screen, control, clipboard, file transfer, sound
5. Person can revoke control at any time
6. Unattended password has its own permission list

## Rust Backend Architecture

### Crate Organization (`crates/`)

| Crate | Responsibility | Key Dependencies |
|---|---|---|
| `vnc-core` | RFB protocol, encodings, security, input, clipboard, session, reconnect | `remote-core`, `remote-pixel`, no Tauri |
| `vnc-transport` | TCP, TLS with trust-on-first-use pinning (rustls) | `rustls`, `tokio`, `hyper` |
| `vnc-discovery` | mDNS, subnet scan, banner fingerprint, name resolution, WoL | `mdns`, `net` |
| `vnc-store` | SQLite host profiles, keychain credentials, thumbnails | `rusqlite`, keychain/svc dependencies |
| `vnc-files` | SFTP file transfer and SSH tunnelling (russh) | `russh`, `tokio` |
| `vnc-input-capture` | Platform global input capture | Platform APIs (`CGEventTap`, `SetWindowsHookExW`) |
| `remote-core` | Protocol-agnostic session contract | None (dependency-free) |
| `remote-pixel` | Pixel format conversion, no dependencies | None |
| `rdp-core` | RDP session, connection state machine, channels, lifecycle | `remote-core`, `remote-pixel` |
| `rdp-codecs` | RDP bitmap decoders as pure functions | None |
| `rdp-auth` | CredSSP, SPNEGO, NTLMv2 pure state machines | None |
| `ssh-core` | SSH terminal, PTY, command execution | `tokio`, `libc` |
| `ssh-transport` | SSH tunnel implementation (russh) | `russh`, `tokio` |
| `boundary-*/` | Boundary protocol components | Varies |
| `agent-*/` | AI agent control plane components | Varies |

### Key Backend Invariants (from ARCHITECTURE.md)

1. **`vnc-core` does NOT depend on Tauri** - UI agnostic, so frontend can be replaced without touching protocol code
2. **Whole framebuffers never cross IPC** - travel as binary dirty-rect messages over Tauri channel + WebGL2 upload
3. **`remote-core` contract** shared between VNC and RDP (SessionState, SessionEvent, SessionStats, ClientCommand, CredentialRequest, QualityPreset, PinScheme, Rect)
4. **Every crate parsing remote bytes** declares `#![forbid(unsafe_code)]` (except `vnc-input-capture`)
5. **All reads from wire buffer are bounds-checked** - return errors rather than panicking
6. **Panics from network input treated as security bugs**, not robustness bugs

### Protocol Registry (`src-tauri/src/state.rs`)

The `ProtocolRegistry` in `AppState` dispatches `connect_session` to the appropriate driver:

```rust
pub struct ProtocolRegistry {
    pub boundary: Arc<boundary_driver::BoundaryDriver>,
    drivers: Vec<Arc<dyn ProtocolDriver>>,
}

impl ProtocolRegistry {
    pub fn new(host_keys: Arc<Mutex<ssh_transport::HostKeyStore>>) -> Self {
        let boundary = Arc::new(boundary_driver::BoundaryDriver::default());
        boundary.set_video_area(true);
        Self {
            boundary: boundary.clone(),
            drivers: vec![
                boundary,
                Arc::new(VncDriver::new()),
                Arc::new(RdpDriver::new()),
                Arc::new(SshDriver::new(host_keys)),
            ],
        }
    }

    pub fn get(&self, kind: ProtocolKind) -> Option<&Arc<dyn ProtocolDriver>> {
        self.drivers.iter().find(|d| d.kind() == kind)
    }
}
```

Currently registered protocols: Boundary, VNC, RDP, SSH

### Session Management (`AppState`)

- `sessions: Arc<Mutex<HashMap<String, SessionEntry>>>` - Live session registry
- Each `SessionEntry` contains:
  - `handle: SessionHandle` - command sender, cancel token
  - `window_label: String` - webview window label
  - `profile_id: Option<String>` - saved host profile, if any
  - `address: String` - remote endpoint
  - `port: u16` - remote port
  - `started_at: Instant` - session start time
  - `thumbnails: ThumbnailPolicy` - thumbnail capture budget
  - `last_pointer_mask: AtomicI32` - pointer button mask
  - `facts: Arc<Mutex<SessionFacts>>` - session lifecycle facts
  - `delivered: AtomicU64` - frame delivery counter

### Credential Storage (`vnc-store`)

**SQLite Tables**:
- `hosts` - Host profiles with all settings
- `host_tags` - Tag assignments
- `host_groups` - Group hierarchy
- `credentials` - Saved passwords per protocol
- `stored_credentials` - Credential profiles (password/ssh-key kind, vault refs)
- `history` - Connection history
- `thumbnails` - PNG thumbnail bytes

**Keychain Integration**:
- macOS: Keychain Services
- Windows: Credential Manager (DPAPI)
- Linux: Secret Service (libsecret)
- **Encrypted file fallback**: XChaCha20-Poly1305 under Argon2id-derived key

**Security Invariant**: Passwords never written to SQLite until server proves them. Test asserts this.

### Tauri Commands Architecture (`src-tauri/src/commands/`)

Over 80 commands organized by function:

**Hosts** (`commands/hosts.rs`): list_hosts, get_host, save_host, delete_host, groups, tags

**Sessions** (`commands/session.rs`): connect_session, disconnect_session, send_input, set_quality, request_resize, send_clipboard, provide_credentials, cancel_credentials, fullscreen_session, leave_fullscreen, trust_certificate, forget_certificate

**Credentials** (`commands/credentials.rs`): save_password, has_password, saved_user_names, delete_password, credential_backend, unlock_credentials, credential_status

**Discovery** (`commands/discovery.rs`): start_discovery, stop_discovery, scan_network, stop_scan, deep_probe, local_subnets, scan_networks, wake_host

**Support** (`commands/support.rs`): support_state, support_share, support_stop, support_full_invitation, support_answer, support_set_control, support_set_tools, support_pair, support_set_unattended, support_set_service_choices, support_set_helper_permissions, support_set_password_permissions, support_setup_status, support_set_up, support_open_support, support_sync_installed, support_set_clipboard, support_set_sound

**Agent** (`commands/agent.rs`): agent_status, agent_take_the_wheel, agent_requests, agent_requests_mute, agent_requests_unmute, agent_register_with_claude, agent_setup_agents, agent_remove_from_agents

**Files** (`commands/files.rs`): Files SFTP sidecar - files_probe, files_connect, files_disconnect, files_status, files_home, files_list, files_mkdir, files_remove, files_rename, files_upload, files_download, files_cancel, files_local_*

**SSH** (`commands/ssh.rs`): ssh_probe, ssh_list_local_keys, ssh_list_wsl_distros, ssh_connect, ssh_send, ssh_resize, ssh_reconnect_now, ssh_disconnect

**Providers** (`commands/providers.rs`): secret_provider_catalog, secret_providers, detect_secret_provider_program, add_secret_provider, remove_secret_provider, request_secret_provider_unlock, secret_provider_unlock_prompt, unlock_secret_provider, lock_secret_provider, search_secret_provider, secret_provider_bindings, revoke_secret_provider_binding

**Updates** (`commands/updates.rs`): update_status, update_check

**IPC Contract**: Every command has exact JS call signature and return type documented in `src-tauri/IPC_CONTRACT.md`. Rules:
1. Argument names: camelCase JS → snake_case Rust
2. Casing of returned data: `vnc_store::models` is camelCase; `vnc_core::SessionStats` is snake_case; `SessionState` and `QualityPreset` are kebab-case
3. Whole structs, not patches: `save_host`/`save_group`/`save_tag` deserialize complete struct
4. Binary bodies: `send_input` and `capture_thumbnail` take raw `ArrayBuffer` with metadata in headers
5. Errors: Every command returns `Result<_, String>`; rejection surfaces as thrown string in JS
6. Types live in `remote-core` and `vnc-store`, re-exported at old `vnc_core::` paths

## Tauri Communication

### Command Invocation (Frontend)
```ts
// Example: connect to a session
const outcome = await invoke<SessionConnectOutcome>("connect_session", {
    profileId: host.profileId,
    address: host.address,
    port: host.port,
    acceptSshHostKey: true,
});
```

### Event Channel (`session://event`)
```ts
// Listen for session events
safeListen<{ type: string; message?: string }>("session://event", (e) => {
    // Handle events like ssh-attached, ssh-notice, credentials-required, session-state-changed, etc.
});
```

### Binary Framebuffer Channel
- Frame updates sent as `ArrayBuffer` bodies with metadata in headers
- Each message is a dirty rect (x, y, width, height) + cursor info
- Uploaded to single WebGL2 texture, replacing old pixels
- Never whole framebuffers - performance critical

### Window Management
- Library window: hosts list with thumbnails
- Session windows: one per machine, or tabs in main window
- Split view: panes arranged in row/column grid
- Fullscreen: toolbar stays, tab strip steps aside (per issue #104)
- System tray: global shortcuts, capture escape hatch

## Database Schema

### SQLite (`crates/vnc-store`)

```sql
-- hosts table
CREATE TABLE hosts (
    id TEXT PRIMARY KEY,           -- UUID
    friendly_name TEXT,            -- User-friendly name
    address TEXT,                  -- IP or hostname
    port INTEGER,                  -- Default port for protocol
    group_id TEXT,                 -- FK to host_groups
    os_hint TEXT,                  -- macOS/Windows/Linux hint
    server_hint TEXT,              -- Server type hint
    security_pref TEXT,            -- Security preference
    quality_pref TEXT,             -- Quality preset
    color_depth TEXT,              -- Color depth
    scaling_mode TEXT,             -- Scaling mode
    keyboard_mode TEXT,            -- Keyboard mode
    passthrough TEXT,              -- Pass-through setting
    view_only INTEGER,             -- View-only flag
    ssh_tunnel TEXT,               -- SSH tunnel config (JSON)
    wol_mac TEXT,                  -- Wake-on-LAN MAC
    wol_broadcast TEXT,            -- WoL broadcast address
    network_id TEXT,               -- Network identification
    cert_pin TEXT,                 -- TOFU certificate pin
    has_password INTEGER,          -- Whether host has a password
    thumbnail_at INTEGER,          -- Thumbnail capture timestamp
    last_connected INTEGER,        -- Last connection timestamp
    connect_count INTEGER,         -- Total connection count
    protocol TEXT,                 -- "vnc", "rdp", or "ssh"
    rdp_settings TEXT,             -- RDP settings JSON (nullable)
    ssh_settings TEXT,             -- SSH settings JSON (nullable)
    mac_session TEXT,              -- macOS session mode
    credential_id TEXT,            -- Linked saved credential ID
    created_at INTEGER,            -- Creation timestamp
    updated_at INTEGER             -- Last update timestamp
);

-- host_tags table
CREATE TABLE host_tags (
    host_id TEXT,                  -- FK to hosts.id
    tag_id TEXT,                   -- FK to tags.id
    PRIMARY KEY (host_id, tag_id)
);

-- host_groups table
CREATE TABLE host_groups (
    id TEXT PRIMARY KEY,           -- UUID
    name TEXT,                     -- Group name
    parent_id TEXT,                -- FK to self (for hierarchy)
    sort INTEGER                   -- Sort order
);

-- credentials table
CREATE TABLE credentials (
    id TEXT PRIMARY KEY,           -- UUID
    name TEXT,                     -- Credential name
    kind TEXT,                     -- "password" or "ssh-key"
    username TEXT,                 -- User name
    domain TEXT,                   -- Logon domain (RDP)
    key_path TEXT,                 -- SSH key file path
    has_secret INTEGER,            -- Whether secret is stored
    vault TEXT,                    -- Password manager vault ref (JSON)
    created_at INTEGER,
    updated_at INTEGER
);

-- stored_credentials (junction)
CREATE TABLE stored_credentials (
    credential_id TEXT,            -- FK to credentials.id
    host_id TEXT,                  -- FK to hosts.id
    PRIMARY KEY (credential_id, host_id)
);

-- history table
CREATE TABLE history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    host_id TEXT,                  -- FK to hosts.id
    connected_at INTEGER,          -- Connection timestamp
    duration_s INTEGER,            -- Duration in seconds
    security_type TEXT,            -- Security type used
    disconnect_reason TEXT,        -- Why connection ended
    protocol TEXT                  -- VNC, RDP, or SSH
);
```

## Authentication Architecture

### Per-Protocol Authentication

| Protocol | Methods |
|---|---|
| **VNC** | None, VncAuth (DES, 8-char truncation), VeNCrypt, RA2, Apple DH, MS-Logon, Tight security negotiation |
| **RDP** | NLA (Network Level Authentication), Gateway, RD Gateway, CredSSP, SPNEGO, NTLMv2 |
| **SSH** | Public key, password, keyboard-interactive, agent forwarding |
| **Boundary** | Code-based approval, invitation-based, code service |

### Credential Storage Hierarchy

1. **OS Keychain** (primary): Platform-native secure storage
   - macOS: Keychain Services with access groups
   - Windows: Credential Manager (DPAPI-protected)
   - Linux: Secret Service (D-Bus, libsecret)

2. **Encrypted File Fallback** (secondary): XChaCha20-Poly1305 under Argon2id-derived key
   - Used when keyring is locked or headless machines
   - Key derivation: Argon2id with bound KDF parameters as AAD

3. **Password Managers** (opt-in): Bitwarden via credential providers
   - User adds provider via Preferences → Security → Password Managers
   - Secrets fetched at connect time only, never stored long-term
   - Provider registry starts empty; nothing runs until opt-in

### TOFU (Trust-on-First-Use) Certificate Pinning

- rustls-based TLS with pinned certificates per (host, port)
- Changed certificates surface rather than silently accepted
- Pins stored in SQLite `cert_pin` column of hosts table
- Same pin store shared between RFB tunnel and SFTP sidecar

### Discovery Security

- mDNS/LLMNR/NetBIOS responses treated as hostile input
- DNSSRV records parsed with length/count validation
- Subnet scan rate-limited and polite (max 500 conn/sec, max 200 open at once)
- Every discovery response rendered carefully in UI with name sanitization

## Remote Desktop Functionality

### VNC Remote Desktop

1. **Connection**: RFB handshake → security negotiation → authentication → session begin
2. **Framebuffer**: Server sends updates via encoding (Raw, CopyRect, RRE, Hextile, Zlib, ZRLE, Tight, H.264)
3. **Decoding**: Pure Rust decoders, `#![forbid(unsafe_code)]`
4. **Pixel Format**: BGRA8888, palette modes, cursor handling
5. **Quality**: Adaptive auto-tuner with duty cycle pacing and latency cap
6. **Encodings**: Raw (uncompressed), CopyRect (copy), RRE (run-length), Hextile (2x2 blocks), Zlib, ZRLE (run-length), Tight (heuristic), H.264 (hardware-accelerated via WebCodecs)
7. **Cursor**: Rich cursor support with alpha channel, cursor pseudo-encodings
8. **Clipboard**: Extended clipboard with UTF-8, RTF, HTML; legacy Latin-1 fallback
9. **Resize**: Remote resize through Extended Desktop Size extension
10. **Reconnect**: Automatic with backoff jitter, preserves session state

### RDP Remote Desktop

1. **Connection**: X.224 negotiation → NLA authentication → security exchange → channel setup
2. **Channels**: Virtual channel support for clipboard, microphone, drive redirection
3. **Bitmaps**: Decoders as pure functions over caller-owned buffers
4. **Audio**: Optional play-locally or leave-at-server
5. **RemoteApp**: Individual application windows rather than full desktop
6. **Network Level Authentication**: CredSSP or NTLMv2 before full session
7. **Gateway**: RD Gateway for external network access

### SSH Remote Desktop/Terminal

1. **Connection**: SSH handshake → PTY allocation → session begin
2. **Terminal**: PTY with multiplexer support (psmux, tmux, screen, zellij)
3. **File Transfer**: SFTP via russh, dual-pane browser with drag-and-drop
4. **Tunnels**: `direct-tcpip` channel for VNC/RDP over SSH
5. **Command Execution**: Remote shell commands with resize support
6. **WSL Distro List**: Enumerate WSL distributions on Windows hosts
7. **Host Key Verification**: TOFU pinning, first-connect prompt

## Recording Functionality

### Thumbnail Capture

- **Per-session budget**: `ThumbnailPolicy` tracks captured rect budget per session
- **Debounce**: Prevents flood of thumbnails during rapid updates
- **Storage**: PNG bytes stored in SQLite `thumbnails` table
- **Retrieval**: `get_thumbnail` Tauri command returns `ArrayBuffer` of PNG
- **Display**:Thumbnail shown in library list as live preview of last connected state

### Session Recording (Future/Existing)

- Per CHANGELOG: No explicit session recording feature in 0.37.9
- Reconnect preserves session state (framebuffer, cursor position, input state)
- Adaptive quality tuner maintains performance during reconnect

## Existing Workflows

### Connecting to a Saved Host

1. User selects host from library → `list_hosts` command
2. `open_session_window` with `profileId` → generates session window params
3. `connect_session` with `profileId` → resolves endpoint, protocol, credentials
4. Credentials resolved: keychain → encrypted file → prompt (never sent to webview)
5. Protocol driver spawns session task
6. Framebuffer updates arrive as dirty rects → WebGL2 texture
7. Session state: `Idle` → `Negotiating` → `Connected`

### Ad-Hoc (Quick Connect)

1. User types `host:5901` or `rdp://address` in address bar
2. `connect_session` with ad-hoc params (no profile)
3. Protocol resolved from prefix or defaults to VNC
4. Same credential flow as saved hosts

### AI Agent Control Plane (dvv)

1. Person enables "AI Agents" panel, registers `dvv`
2. Agent calls `dvv_hosts` → finds saved machines
3. Agent calls `dvv_open{"hostId": "..."}` → acquires connection
4. Agent calls `dvv_screen{...}` → observation (screenshot + geometry + state)
5. Agent calls `dvv_type`/`dvv_click` → `send_input`
6. Loop: observe → decide → act (fenced for geometry generation)
7. Person can take wheel at any time

### Support Session (Unattended Access)

1. Person enables unattended access in DeskVNC Support
2. Helper connects with code or invitation
3. Service shows approval window to person at remote computer
4. Once approved: full session with screen, control, clipboard, files, sound
5. Person can revoke at any time

### File Transfer (SFTP)

1. Files panel opens SSH tunnel to host
2. Credentials resolved (keychain → saved credential → Bitwarden)
3. Dual-pane browser navigates remote filesystem
4. Drag-and-drop or button-driven upload/download
5. Credentials used only within session task, never exposed to webview

### Subnet Scan

1. User triggers `scan_network` with CIDR ranges
2. Rate-limited probes to each address (ports 5900, 3389, 5940)
3. Banner fingerprinting to identify service types
4. Results displayed in library as "Nearby" computers
5. One scan at a time per process (enforced by DiscoveryState)

### Wake-on-LAN

1. User triggers `wake_host` with target profile ID
2. Magic packet sent to WoL MAC address
3. Packet directed to broadcast or specific MAC
4. Machine wakes and appears in discovery

## Module Dependencies

```
vnc-core → remote-core, remote-pixel (re-exports at old paths)
vnc-transport → rustls, tokio, hyper
vnc-discovery → mdns, net
vnc-files → russh, tokio
vnc-input-capture → platform APIs (no network)
rdp-core → remote-core, remote-pixel
rdp-codecs → none (pure functions)
rdp-auth → none (pure state machines)
ssh-core → tokio, libc
ssh-transport → russh, tokio
remote-core → none (dependency-free)
remote-pixel → none (dependency-free)
boundary-* → varies
agent-* → varies
```

### Cross-Crate Re-exports

- `vnc_core::Rect` and `vnc_core::pixel::convert_to_rgba` resolve to `remote-pixel` types
- `vnc_core::SessionStats`, `SessionState`, `ClientCommand`, `CredentialRequest`, `QualityPreset` resolve to `remote-core` types
- `VncDriver` type resolves to `vnc_core::VncDriver` (this crate's `remote_core::ProtocolDriver`)

## Security Architecture Summary

- **No secrets in SQLite**: Credentials never written until server proves them
- **TOFU certificate pinning**: Per (host, port) pins, changed certs surface
- **Input validation**: All wire reads bounds-checked, errors not panics
- **Hostile input**: Discovery, clipboard, file transfers all treated as potentially attacker-controlled
- **No `unsafe` in protocol crates**: Only `vnc-input-capture` uses platform APIs
- **Password manager secrets**: Fetched at connect time, never stored long-term
- **Clipboard**: Extended payloads attacker-sized; legacy fallback handled carefully
- **File paths**: Remote filenames validated before local path construction

## Performance Considerations

- **Dirty rect over whole framebuffer**: Binary messages, not serialised frames
- **WebGL2 texture upload**: Single texture, partial updates via dirty rects
- **Adaptive quality tuner**: Auto-tunes JPEG quality/subsampling against measured throughput
- **Pacing and latency cap**: Prevents overwhelming slow links
- **LRU context eviction** (H.264): Maximum 64 contexts, evicts least recently used
- **Frame budget**: Configurable per-quality-preset, governs max rects per update
- **Subnet scan rate cap**: Polite on shared networks, respects user confirmation for large ranges