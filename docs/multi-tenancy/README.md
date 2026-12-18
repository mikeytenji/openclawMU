# Multi-Tenancy

OpenClawMU extends OpenClaw with enterprise-grade multi-tenancy, allowing multiple isolated users (tenants) to share a single gateway instance while maintaining complete data isolation.

## Features

### Core Multi-Tenancy

- **Tenant Isolation**: Complete data isolation per tenant (sessions, memory, plugins, sandboxes)
- **Per-Tenant Authentication**: Secure tokens with SHA-256 hashing and timing-safe comparison
- **Configuration Overlays**: Per-tenant config limited to an allow-list of keys
- **Usage Tracking**: Token usage, cost tracking, and historical snapshots

### Sandbox & Terminal

- **Bubblewrap Sandbox**: Lightweight Linux namespace isolation (no root required)
- **Docker Support**: Full container isolation with cgroups and seccomp
- **Web Terminal**: Browser-based xterm.js terminal to tenant sandboxes

### Integration Features

- **Cron Jobs**: Tenant-isolated scheduled jobs (separate store, manual triggers)
- **Skills Management**: Per-tenant skill installation in workspace
- **Device Pairing**: Tenant-isolated device pairing and token management
- **Node Pairing**: Tenant-scoped node pairing and commands
- **Session Scoping**: All session keys prefixed with tenant ID

### HTTP API Integration

- **OpenAI Compatibility**: `/v1/chat/completions` (operator token only; tenant tokens are refused for now)
- **OpenResponses**: `/v1/responses` (operator token only; tenant tokens are refused for now)
- **Internal API**: Control plane endpoints for tenant management

### Backup & Restore

- **S3 Backend**: AWS S3, MinIO, GCS, and other S3-compatible storage
- **Security**: Path traversal protection in tar extraction
- **Archive Format**: Plain `.tar.gz` per tenant, documented in [backups.md](backups.md); no backup-history file is written yet

## Quick Start

### Create a Tenant

```bash
openclaw tenants create demo
```

This outputs a tenant token in the format `tenant:demo:xxxxx`.

### Connect as a Tenant

Tenant tokens are refused unless `gateway.multiTenant: true` is set (see [Configuration](#configuration)).

```bash
# Using environment variable
OPENCLAW_GATEWAY_TOKEN="tenant:demo:xxxxx" openclaw chat

# Using CLI argument
openclaw --remote-token "tenant:demo:xxxxx" chat
```

### List Tenants

```bash
openclaw tenants list
```

### Rotate Tenant Token

```bash
openclaw tenants token demo
```

### Remove a Tenant

```bash
openclaw tenants remove demo --force --delete-data
```

## Configuration

In-gateway tenant mode is **off by default**. Tenant tokens are refused, and tenant cron schedulers are not started, unless you opt in explicitly:

```json5
{
  gateway: {
    multiTenant: true, // Required for tenant tokens (default: false)
    controlPlaneToken: "secret-token", // For internal HTTP API
  },
}
```

When `multiTenant` is `true` the gateway logs a warning at startup. In-gateway tenant mode is deprecated, and its isolation is not strong enough for untrusted tenants: only issue tenant tokens to people you trust with this gateway and its host, or run one gateway per tenant. If the tenant registry has entries but `multiTenant` is not `true`, the gateway logs a notice and refuses their tokens.

Failed tenant token attempts are rate limited per client IP, like other gateway credentials. If `tenants.json` cannot be parsed, tenant tokens are refused and tenant commands fail with an error; the file is never treated as empty.

## Data Isolation

Each tenant's data is stored in a separate directory:

```
~/.openclaw/
├── tenants.json                    # Tenant registry
├── tenants/
│   └── {tenantId}/
│       ├── openclaw.json           # Tenant config overlay
│       ├── workspace/              # Working directory (mounts at /workspace in sandbox)
│       ├── agents/
│       │   └── {agentId}/
│       │       └── sessions/       # Session transcripts
│       ├── memory/                 # Embedding database
│       │   └── {agentId}.sqlite    # Per-agent memory DB
│       ├── plugins/                # Installed skills
│       ├── sandboxes/              # Sandbox state
│       ├── credentials/            # Auth tokens
│       ├── cron/
│       │   └── jobs.json           # Tenant cron jobs
│       ├── usage/
│       │   ├── current.json        # Current period usage
│       │   ├── {yyyy-mm}.json      # Historical usage
│       │   └── rate-limits.json    # Rate limit state
│       └── backups.json            # Reserved for backup metadata (not written yet)
```

### Session Key Scoping

All tenant session keys are prefixed with `tenant:{tenantId}:` to ensure isolation:

- Format: `tenant:{tenantId}:agent:{agentId}:{rest}`
- Prevents cross-tenant session access
- Enforced in both WebSocket and HTTP handlers

## Gateway Methods

### Tenant-Allowed Methods (54 total)

Tenants can only call these methods. All others are blocked with "method not available for tenant token".

| Category              | Methods                                                                                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tenant Management** | `tenants.get`, `tenants.rotate`, `tenants.backup`, `tenants.backups.list`, `tenants.restore`, `tenants.delete`, `tenants.usage`, `tenants.quota.status`, `tenants.usage.history` |
| **Terminal**          | `terminal.spawn`, `terminal.write`, `terminal.resize`, `terminal.close`, `terminal.list`                                                                                         |
| **Config**            | `config.get`, `config.set`, `config.patch`, `config.schema`                                                                                                                      |
| **Agents**            | `agents.list`, `agents.create`, `agents.update`, `agents.delete`, `agents.files.list`, `agents.files.get`, `agents.files.set`                                                    |
| **Sessions**          | `sessions.list`, `sessions.preview`                                                                                                                                              |
| **Cron**              | `cron.list`, `cron.add`, `cron.update`, `cron.remove`, `cron.status`, `cron.runs`, `cron.run`                                                                                    |
| **Skills**            | `skills.status`, `skills.bins`, `skills.update`                                                                                                                                  |
| **Channels**          | `channels.status` (catalog only, no operator account data)                                                                                                                       |
| **Voice Wake**        | `voicewake.get`, `voicewake.set`                                                                                                                                                 |
| **Devices**           | `device.pair.list`, `device.pair.approve`, `device.pair.reject`, `device.token.rotate`, `device.token.revoke`                                                                    |
| **Nodes**             | `node.pair.request`, `node.pair.list`, `node.pair.approve`, `node.pair.reject`, `node.pair.verify`, `node.rename`, `node.list`, `node.describe` (own pairing store only)         |
| **Health**            | `health`                                                                                                                                                                         |

### Admin-Only Methods

These methods are blocked for tenant tokens:

- `wizard.*` — Configuration wizard
- `status`, `usage.status`, `usage.cost`, `logs.tail` — Global status and logs
- `tenants.list`, `tenants.create` — Tenant administration
- `sessions.patch`, `sessions.reset`, `sessions.delete`, `sessions.compact` — Session modification

## CLI Commands

```bash
openclaw tenants create <tenantId>   # Create a new tenant
openclaw tenants list                # List all tenants
openclaw tenants info <tenantId>     # Get tenant details
openclaw tenants token <tenantId>    # Rotate token
openclaw tenants remove <tenantId>   # Remove tenant
```

### Tenant ID Format

- Pattern: `^[a-z0-9][a-z0-9_-]{0,31}$`
- Length: 1-32 characters
- Characters: lowercase alphanumeric, hyphens, underscores
- Examples: `demo`, `user-123`, `prod_tenant`

## Security

### Authentication

- **Token Format**: `tenant:{tenantId}:{secret}` (32 bytes base64url encoded)
- **Storage**: SHA-256 hashing before storage
- **Comparison**: Timing-safe comparison (`crypto.timingSafeEqual()`)
- **Rotation**: Support for token rotation with single-use plaintext return
- **Disabled Flag**: Ability to disable tenant without deleting data

### Authorization

- Role-based: `operator` scope with explicit method matching
- Tenant tokens: only allowed methods from TENANT_ALLOWED_METHODS
- Method authorization via `authorizeGatewayMethod()`

### Sandbox Security

- Read-only root filesystem
- User namespace isolation (non-root capable)
- Network namespace isolation option
- Resource limits via systemd-run (CPU, memory, processes)
- Symlink/path-traversal protection in tar extraction

### Config Overlay Security

- Tenants can only set an allow-list of keys: `agents.list[]` entries (`id`, `default`, `name`, `model`, `skills`, `identity`, `humanDelay`) and `skills.entries.<key>` (`enabled`, `apiKey`, `config`). Anything else (for example `tools`, `env`, `plugins`, `hooks`, `channels`, `agents.defaults`, an agent's `workspace` or `agentDir`, or a skill's `env`) is refused by `config.set`/`config.patch` with an error naming the key.
- A tenant agent's workspace and `agentDir` are always derived from the tenant state directory; a tenant without agents gets its own default `main` agent there.
- `config.get` for a tenant returns only the tenant's overlay, never the operator's config.
- Tenant cron jobs never deliver through the gateway's channels, and tenant schedulers never run the gateway heartbeat.
- Deep merge prevents full config overwrite

## Sandbox Backends

### Bubblewrap (bwrap)

Bubblewrap provides lightweight Linux user-namespace isolation without requiring root or a container runtime.

Install bubblewrap:

```bash
# Debian/Ubuntu
apt install bubblewrap

# Fedora
dnf install bubblewrap

# Arch
pacman -S bubblewrap
```

Features:

- User namespaces (no root required)
- Network isolation
- Read-only root filesystem
- Process and IPC isolation

### Docker

Docker provides full container isolation with cgroups, seccomp, and AppArmor support.

Features:

- Image management
- Cgroup resource limits
- Seccomp profiles
- AppArmor profiles

## Web Terminal

Tenants can access their sandbox environment through a web-based terminal using xterm.js.

The terminal connects via WebSocket to the gateway, which spawns an interactive shell inside the tenant's bwrap sandbox.

### Terminal Gateway Methods

| Method            | Description                   | Access                          |
| ----------------- | ----------------------------- | ------------------------------- |
| `terminal.spawn`  | Spawn a new terminal session  | Tenant auth required            |
| `terminal.write`  | Write data to a terminal      | Owner tenant or admin           |
| `terminal.resize` | Resize terminal (cols/rows)   | Owner tenant or admin           |
| `terminal.close`  | Close a terminal session      | Owner tenant or admin           |
| `terminal.list`   | List active terminal sessions | Tenant sees own, admin sees all |

### Terminal Events

The gateway broadcasts terminal events to connected clients:

- `terminal.output` - Terminal output data
- `terminal.exit` - Terminal process exited

### Usage Example

```typescript
// Using the xterm-terminal web component
import { XtermTerminal } from "@openclaw/ui/terminal";

const terminal = document.createElement("xterm-terminal");
terminal.gatewayUrl = "wss://gateway.example.com";
terminal.token = "tenant:demo:xxxxx";
terminal.autoConnect = true;
document.body.appendChild(terminal);
```

## Cron Jobs

Tenants have isolated cron job storage and management with full scheduling support.

### How It Works

- Tenant jobs stored in `{tenantDir}/cron/jobs.json`
- Tenant-isolated cron service with auto-scheduling
- Uses standard cron expression format
- Jobs can be manually triggered via `cron.run`

### Cron Methods

| Method        | Description      | Access |
| ------------- | ---------------- | ------ |
| `cron.list`   | List cron jobs   | Tenant |
| `cron.add`    | Create new job   | Tenant |
| `cron.update` | Update job       | Tenant |
| `cron.remove` | Delete job       | Tenant |
| `cron.status` | Get job status   | Tenant |
| `cron.runs`   | View job runs    | Tenant |
| `cron.run`    | Manually trigger | Tenant |

## Skills & Plugins

Tenants can manage skill settings within their workspace. Installing skills (`skills.install`) is admin-only, because installers run on the gateway host.

- Skills installed in `{tenantDir}/workspace/`
- Config overlay allows per-tenant skill settings
- Bins requirements tracked per skill

### Skills Methods

| Method           | Description            | Access |
| ---------------- | ---------------------- | ------ |
| `skills.status`  | Check skill status     | Tenant |
| `skills.bins`    | List required binaries | Tenant |
| `skills.install` | Install skills         | Admin  |
| `skills.update`  | Update skill settings  | Tenant |

## Usage Tracking & Quotas

### Tracked Metrics (per month)

- **Tokens**: Total, input, output, cache read/write
- **Cost**: Monthly cost in cents
- **Disk**: Workspace, agent data, memory DB
- **Sessions**: Total, active, messages
- **API**: Requests per minute/hour
- **Sandbox**: CPU seconds, peak memory

### Quota Limits (configurable)

- Monthly token limits (soft/hard)
- Monthly cost limits (soft/hard)
- Disk space limits
- Concurrent session limits
- Rate limits (requests/minute, requests/hour)
- Sandbox resource limits (CPU %, memory, PIDs)

### Usage Methods

| Method                  | Description        | Access |
| ----------------------- | ------------------ | ------ |
| `tenants.usage`         | Get current usage  | Tenant |
| `tenants.quota.status`  | Check quota limits | Tenant |
| `tenants.usage.history` | View usage history | Tenant |

## Backup and Restore

Tenant data can be backed up to S3-compatible storage (AWS S3, MinIO, GCS, etc.). The archive format, object key layout, and restore behaviour are documented in [Per-Tenant Backup Archive Format](backups.md).

### Backup Gateway Methods

| Method                   | Description            | Access                |
| ------------------------ | ---------------------- | --------------------- |
| `tenants.backup`         | Backup tenant to S3    | Owner tenant or admin |
| `tenants.restore`        | Restore tenant from S3 | Admin only            |
| `tenants.backups.list`   | List tenant backups    | Owner tenant or admin |
| `tenants.backups.delete` | Delete a backup        | Admin only            |

### Backup Configuration

Backup storage for tenant-initiated requests is set by the operator in `gateway.tenantBackups`:

```json5
{
  gateway: {
    tenantBackups: {
      bucket: "my-backups", // Required
      endpoint: "https://minio.local", // For S3-compatible
      region: "us-east-1",
      prefix: "openclaw-backups", // Default "backups"
    },
  },
}
```

When a tenant token calls `tenants.backup`, `tenants.backups.list` or `tenants.restore`, the gateway always uses this storage; requests that include `bucket`, `endpoint`, `region` or `prefix` are rejected, and tenant backups are unavailable until `gateway.tenantBackups` is set. Each tenant's archives live under `<prefix>/<tenantId>/`, and `tenants.restore` from a tenant only accepts a key directly under that tenant's own prefix. Admin callers may still pass storage parameters explicitly.

Admin callers can pass S3 configuration explicitly:

```typescript
{
  bucket: "my-backups",           // Required
  endpoint: "https://minio.local", // For S3-compatible
  region: "us-east-1",
  prefix: "openclaw-backups"
}
```

S3 credentials are resolved server-side (for example via IAM role, IRSA, or server environment).

### CLI Usage

```bash
# Backup a tenant
openclaw tenants backup demo --bucket my-backups

# List backups
openclaw tenants backups demo --bucket my-backups

# Restore a tenant
openclaw tenants restore demo --bucket my-backups --key backups/demo/2026-02-08.tar.gz
```

### Security

- Path traversal protection in tar extraction
- Symlink validation before extraction
- Secure tar creation with explicit paths

## HTTP API Scoping

Tenant tokens do not work with the OpenAI-compatible and OpenResponses HTTP endpoints yet.

### Session Key Scoping

Tenant tokens are refused (403) on `/v1/chat/completions` and `/v1/responses`, as on `/tools/invoke`. These endpoints start agent runs, and agent runs are not yet isolated per tenant: they would use the operator's agent workspace, credentials, memory and tools. Use an operator token for these endpoints, and only on behalf of trusted users.

Session keys sent with an operator token are not changed.

### Endpoints

- `POST /v1/chat/completions`: OpenAI-compatible chat (operator token only)
- `POST /v1/responses`: OpenResponses API (operator token only)

## Internal HTTP API

Control plane endpoints for programmatic tenant management.

### Authentication

Set `gateway.controlPlaneToken` in config and pass via `X-Control-Plane-Token` header.

### Endpoints

| Method | Path                                      | Description             |
| ------ | ----------------------------------------- | ----------------------- |
| GET    | `/internal/v1/status`                     | Server status & metrics |
| GET    | `/internal/v1/tenants/{id}`               | Get tenant info         |
| POST   | `/internal/v1/tenants/{id}`               | Create tenant           |
| DELETE | `/internal/v1/tenants/{id}`               | Delete tenant           |
| POST   | `/internal/v1/tenants/{id}/backup`        | Backup to S3            |
| POST   | `/internal/v1/tenants/{id}/restore`       | Restore from S3         |
| GET    | `/internal/v1/tenants/{id}/backups`       | List backups            |
| DELETE | `/internal/v1/tenants/{id}/backups/{key}` | Delete backup           |

### Status Response

```json
{
  "version": "2026.2.15",
  "status": "healthy",
  "multiTenant": true,
  "metrics": {
    "cpuCount": 8,
    "loadAvg": [1.2, 1.5, 1.3],
    "memoryUsedMB": 512,
    "memoryTotalMB": 16384,
    "uptimeSeconds": 86400
  },
  "tenantsCount": 5
}
```

## Notes & Limitations

### Current Limitations

- **Wizard**: Configuration wizard is admin-only
- **Global Status**: Tenants cannot view global server status or logs (only health check)

### Design Decisions

- **Single Workspace**: All tenant agents share one workspace at `{tenantDir}/workspace`
- **Config Overlay**: only allow-listed keys can be set by tenants; filesystem paths are never taken from tenant config

## See Also

- [Sandboxing](../gateway/sandboxing.md)
- [Security](../gateway/security/index.md)
