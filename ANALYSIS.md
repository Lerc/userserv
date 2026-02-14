# Analysis of userserv: Privilege Management & Rust Rewrite Assessment

## Project Overview

**userserv** is a user-aware static HTTP/HTTPS server written in **C** with **Node.js** components (for WebSocket support). It was created by Neil Graham (BSD 2-Clause, 2013) and is designed to serve filesystem content over HTTPS while enforcing **per-user Linux permissions** through PAM authentication and Unix privilege dropping.

It is designed to work with [Notanos](https://github.com/Lerc/notanos) as an optional companion.

### Architecture

```
HTTPS Client (:443)
       |
   socat (SSL/TLS termination, external)
       |
   localhost:8082
       |
   userserv (C, running as root)
       |--- Forks per connection
       |--- Authenticates via PAM
       |--- Drops privileges to user UID via setuid()/setgid()
       |
   [User-context process]
       |--- Serves files (GET)
       |--- Lists directories via `jsondir` (JSON output)
       |--- Upgrades to WebSocket (optional, Notanos mode)
              |--- websession.js (WebSocket <-> Unix socket bridge)
              |--- websessionmanager.js (RPC: stat, read, write, mkdir, exec, spawn)
```

### Key Source Files

| File | Lines | Purpose |
|------|-------|---------|
| `userserv.c` | 425 | Main HTTP server, request handling, privilege dropping |
| `authenticationtoken.c` | 115 | PAM authentication, token generation/validation |
| `websocketbridge.c` | 76 | WebSocket upgrade protocol negotiation |
| `handlers.c` | 13 | HTTP handler table |
| `websession.js` | 128 | WebSocket-to-Unix-socket bridge (Node.js) |
| `websessionmanager.js` | 169 | RPC handler for file/exec operations (Node.js) |
| `urlcode.c` | 53 | URL encoding/decoding |
| `readuntil.c` | 42 | Network stream reader |
| `jsondir` | ~20 | Bash script for JSON directory listings |
| `userserv_launch_script.sh` | ~20 | Root-level launcher with socat SSL setup |

---

## Privilege Management Model

userserv uses a **Unix DAC (Discretionary Access Control)** model through **per-connection privilege dropping**. There is no application-level RBAC, ABAC, ACLs, or custom permission system. The entire authorization model is delegated to the Linux kernel's filesystem permissions.

### Step-by-Step Flow

#### 1. Root Startup Requirement

The server **must run as root** (`userserv_launch_script.sh`, lines 2-4):

```bash
if [ "$(whoami)" != 'root' ]; then
    echo "userserv needs to be run as root in order to allow user login"
    exit 1;
fi
```

Root is required to: bind to port 8082, invoke PAM for authentication, and call `setuid()`/`setgid()` to drop to arbitrary user identities.

#### 2. Connection Handling

The main process listens on `localhost:8082` (behind socat's SSL termination on :443). On each incoming connection, it **forks a child process** that inherits root privileges. This child handles the entire request lifecycle.

#### 3. Token-Based Session Authentication

**Cookie check** (`userserv.c`, lines 227-229): Each request is inspected for an existing authentication cookie. If present, `getUserInfo(cookie)` is called to look up the UID.

**Token validation** (`authenticationtoken.c`, lines 7-32): `getUserInfo()` validates the token by:
- Checking token length is between 10-40 characters
- Opening the file `/var/lib/userserv/<token>`
- Reading the UID stored inside the file
- Returning the UID (or -1 if invalid)

**Token storage**: Token files live in `/var/lib/userserv/` with `0600` permissions (owner read/write only). The directory itself is created with `0700` permissions.

#### 4. PAM Authentication (Login)

When no valid token exists and the user POSTs to `/login` (`userserv.c`, lines 232-274):

1. Username and password extracted from form body (`user=...&pass=...`)
2. Password is URL-decoded via `url_decode()`
3. `checkUserPass(user, pass)` invokes PAM (`authenticationtoken.c`, lines 76-115):
   - `pam_start("userserv", user, &conversation, &handle)`
   - `pam_authenticate(handle, 0)` -- validates against system PAM (typically `/etc/shadow`)
   - On success: returns `struct passwd*` with the user's UID, GID, home dir, shell
4. On success: `makeAuthenticationToken(uid, ...)` generates a 32-character random token from `/dev/random`, writes the UID to `/var/lib/userserv/<token>`, and sends it as an HTTP-only Secure cookie
5. On failure: returns `401 Unauthorised`

#### 5. Privilege Drop (The Core Mechanism)

This is the critical security boundary (`userserv.c`, lines 278-287):

```c
struct passwd *pw = getpwuid(uid);
setgid(uid);                          // Drop group privileges
setuid(uid);                          // Drop user privileges -- IRREVERSIBLE
setenv("HOME", pw->pw_dir, 1);
setenv("USER", pw->pw_name, 1);
setenv("SHELL", pw->pw_shell, 1);
```

After `setuid()`, the forked process **permanently becomes** the authenticated user. All subsequent file operations are constrained by that user's Linux filesystem permissions. This is enforced by the kernel, not the application.

#### 6. Filesystem-Based Authorization

After the privilege drop, file access is governed entirely by Unix permissions (`userserv.c`, lines 315-331):

- `stat(fileName, &fileInfo)` checks file existence and accessibility
- If `errno == EACCES`: returns **403 Forbidden** (user lacks read permission)
- If file not found: returns **404 Not Found**
- If `open()` fails: returns **403 Forbidden**
- Only regular files (`S_ISREG`) and directories (`S_ISDIR`) are served

Directory listings are generated by executing the `jsondir` script, which also runs under the dropped user's identity.

#### 7. WebSocket Privilege Inheritance

When the Notanos variant (`naosserv`) handles a WebSocket upgrade (`websocketbridge.c`, lines 49-74):

- The upgrade occurs **after** the privilege drop
- `launch-websession` is `exec()`'d, inheriting the user's UID/GID
- Node.js processes (`websession.js`, `websessionmanager.js`) run as the authenticated user
- `websessionmanager.js` provides RPC operations (stat, read, write, mkdir, exec, spawn) -- all constrained by the user's filesystem permissions

#### 8. Session Cleanup

Old token files are purged daily (`userserv.c`, lines 402-407):

```c
void flushOldFiles() {
    system("find /var/lib/userserv -type f -mtime +1 -exec rm {} \\;");
}
```

This removes tokens older than 1 day, effectively expiring sessions.

---

## Summary of the Privilege Model

| Aspect | Implementation |
|--------|---------------|
| **Authentication** | Linux PAM (system credentials) |
| **Session tokens** | Random 32-char strings stored as files in `/var/lib/userserv/` |
| **Cookie security** | `Secure; HttpOnly` flags |
| **Authorization** | Unix DAC -- kernel-enforced filesystem permissions |
| **Privilege isolation** | `setuid()`/`setgid()` per forked connection |
| **User model** | Linux system users (`/etc/passwd`) -- no app-level roles or groups |
| **Admin vs. regular** | No app-level distinction; determined entirely by Linux UID and file ownership |
| **Token expiry** | File age-based cleanup (>1 day) |
| **User management API** | None -- users are managed at the OS level |

### What is NOT present

- No RBAC (role-based access control)
- No ABAC (attribute-based access control)
- No application-level ACLs
- No capability system
- No fine-grained permission model
- No user/group management endpoints
- No password change or account management features

The design is intentionally minimalist: authenticate the user via PAM, drop to their UID, and let the Linux kernel enforce all access control through standard filesystem permissions.

---

## Security Vulnerabilities in the Current C Implementation

| Vulnerability | File:Line | Severity | Description |
|---|---|---|---|
| Command injection via `popen()` | `userserv.c:336` | CRITICAL | User-derived filenames passed to shell via single-quoted `popen()` -- breakable with embedded quotes |
| Unquoted shell argument | `websocketbridge.c:50` | CRITICAL | WebSocket key from HTTP headers passed to shell unquoted |
| Buffer overflow (`strcpy`/`strcat`) | `authenticationtoken.c:13-14, 54-55` | CRITICAL | Unbounded string copies into 1024-byte buffer |
| Path traversal | `userserv.c:304-311` | HIGH | `url_decode()` output not sanitized for `../` sequences |
| Unchecked `setuid()`/`setgid()` | `userserv.c:280-281` | HIGH | If these calls fail, the process continues as **root** |
| Wrong GID | `userserv.c:280` | HIGH | `setgid(uid)` passes UID as GID instead of `pw->pw_gid` |
| NULL dereference | `userserv.c:279` | HIGH | `getpwuid()` result used without NULL check |
| Weak token entropy | `authenticationtoken.c:43-45` | HIGH | Bit manipulation reduces entropy from ~8 to ~5 bits/byte |
| Unchecked `read()` | `authenticationtoken.c:38` | HIGH | `/dev/random` read result not validated |
| NULL dereference in login | `userserv.c:241-242` | MEDIUM | `strstr()` result used without NULL check |
| Command injection via `mimetype` | `userserv.c:147` | MEDIUM | Double-quoted filename allows backtick/`$()` expansion |

---

## Rust Rewrite Assessment

### Verdict: Excellent candidate for Rust rewrite

### Why Rust is a strong fit

1. **Small, well-scoped codebase** (~850 lines C + ~300 lines JS) -- manageable rewrite effort
2. **Security-critical code** -- privilege management and auth benefit most from Rust's type system
3. **Clean architectural mapping** -- the fork+setuid model works directly with the `nix` crate
4. **Multiple real vulnerabilities** that Rust eliminates structurally (buffer overflows, NULL derefs, command injection, unchecked returns)
5. **Type-safe UID/GID separation** -- prevents the `setgid(uid)` bug at the type level

### Recommended Rust crate mapping

| Component | C (current) | Rust (recommended) |
|---|---|---|
| Accept loop | `socket()`/`bind()`/`listen()` | `socket2` or `std::net::TcpListener` |
| Per-connection isolation | `fork()` | `nix::unistd::fork()` |
| HTTP parsing | Hand-rolled | `httparse` (sync, zero-alloc) |
| Privilege drop | `setuid()`/`setgid()` | `nix::unistd::setresuid()`/`setresgid()` |
| PAM auth | `pam_authenticate()` | `pam-client` crate |
| Token generation | `/dev/random` + bit mangling | `getrandom` + `rand` crates |
| User lookup | `getpwuid()` | `nix::unistd::User::from_uid()` |
| File serving | `stat()`/`open()`/`read()` | `std::fs` with `ErrorKind` matching |
| Socket redirect + exec | `dup2()` + `execv()` | `Command` with `CommandExt::{exec, uid, stdin, stdout}` |
| WebSocket | Custom handshake | `tungstenite` (sync, no Tokio) |

### Critical architectural note

Standard async Rust HTTP frameworks (axum, actix-web, hyper) are **incompatible** with the fork+setuid model because Tokio's runtime state does not survive `fork()`. The Rust port should remain synchronous, using `httparse` for parsing and `tungstenite` for WebSocket -- both sync crates with no async runtime dependency.
