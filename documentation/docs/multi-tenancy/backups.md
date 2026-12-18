# Per-Tenant Backup Archive Format

This page documents the backup format produced by `src/tenants/backup.ts`, so operators can inspect, verify, or migrate a tenant backup by hand. It describes the format as implemented today; planned changes are tracked in [#18](https://github.com/deputyos/openclawMU/issues/18).

## Archive contents

A backup is a single gzipped tar archive (`.tar.gz`) of the tenant's whole state directory, `<stateDir>/tenants/<tenantId>/`. The archive is created from inside that directory with `portable: true`, so entries are relative paths starting with `./` and carry no host-specific user or group names.

Everything under the tenant state directory at backup time is included. Depending on what the tenant has used, that typically means:

- `openclaw.json` (per-tenant config overlay)
- `workspace/`
- `agents/<agentId>/sessions/`
- `memory/<agentId>.sqlite`
- `plugins/`, `sandboxes/`, and `credentials/`
- `cron/jobs.json`
- `usage/` (current snapshot and monthly history)
- `settings/`

There is no exclusion list and no manifest or checksum inside the archive. In particular, `credentials/` is included when present, so treat every archive as secret material: restrict bucket access accordingly and do not share archives outside your backup infrastructure.

What is **not** in the archive:

- Other tenants' state directories.
- The tenant registry (`tenants.json` at the root state directory) or any global gateway config outside the tenant directory.
- The S3 object metadata described below; it lives on the object, not in the tar.
- Backup history. `resolveTenantBackupsPath` in `src/tenants/paths.ts` defines a `backups.json` path inside the tenant directory, but nothing writes that file today.

## Object key layout

Backups are uploaded to S3-compatible storage (AWS S3, MinIO, GCS, and similar). Unless the caller supplies an explicit key, the object key is:

```
<prefix>/<tenantId>/<tenantId>-<timestamp>.tar.gz
```

- `prefix` defaults to `backups` and can be set in the backup config.
- `timestamp` is the backup time as an ISO 8601 UTC string with every `:` and `.` replaced by `-`, so the key needs no escaping.

Example:

```
backups/demo/demo-2026-12-15T10-30-00-000Z.tar.gz
```

The upload sets `ContentType: application/gzip` and three metadata fields on the object:

| Metadata    | Value                                             |
| ----------- | ------------------------------------------------- |
| `tenantId`  | The tenant the archive belongs to                 |
| `timestamp` | The same dashed timestamp used in the file name   |
| `version`   | `"1"`                                             |

The backup config requires a `bucket`. `endpoint` and `region` (default `us-east-1`) select the S3-compatible service; credentials come from the config when both access key fields are set, otherwise from the environment or IAM role. Path-style URLs are forced by default when a custom `endpoint` is set (for example MinIO), and can be overridden with `forcePathStyle`.

Through the gateway, who chooses that storage depends on the caller. Tenant callers (`tenants.backup`, `tenants.backups.list`, `tenants.restore`) always use the operator-configured `gateway.tenantBackups` storage and may not supply `bucket`, `endpoint`, `region`, or `prefix` themselves; tenant backups are unavailable until the operator sets it. Admin callers may name the storage in the request, falling back to `gateway.tenantBackups`. A configured `prefix` has any trailing slashes trimmed before the tenant ID is appended.

## Listing backups

Listing reads the objects under `<prefix>/<tenantId>/` and returns, for each object, its key, size, S3 `LastModified` time, tenant ID, and a timestamp parsed back out of the file name. Results are sorted newest first by `LastModified`.

Two details matter when reading the listing by hand:

- The file name is the authoritative record of when the backup was taken. The parsed `timestamp` field is derived from it by replacing `-` with `:`, which also rewrites the date separators, so prefer the key (or `LastModified`) when you need an exact time.
- Objects under the prefix whose names do not match `<tenantId>-<timestamp>.tar.gz` are still listed; their `timestamp` falls back to the object's `LastModified` time.

Deleting a backup deletes the single object by key. Pruning keeps the newest N backups in listing order and deletes the rest.

## Restore behaviour

Restore takes a tenant ID and an explicit object key. A tenant caller may only restore a key directly under its own `<prefix>/<tenantId>/` prefix naming a single `.tar.gz` archive (no further path segments, no `..`); admin callers are not restricted to that prefix.

1. If the tenant does not exist, it is created first, unless `createIfMissing` is set to `false`, in which case restore fails.
2. The archive is downloaded to a temporary file.
3. The tenant state directory is emptied: every entry inside it is removed recursively. The directory itself is kept and recreated if missing.
4. The archive is extracted into the state directory.
5. The temporary file is deleted, and the result reports the tenant ID, the restore time, and the source key.

Extraction is defensive about paths:

- Absolute paths in the archive are not preserved (`preservePaths: false`), and entries are extracted with no path stripping (`strip: 0`).
- An entry whose resolved path would land outside the tenant state directory is rejected.
- Symbolic links and hard links whose target resolves outside the tenant state directory are rejected; links that stay inside are kept.
- File permissions and modification times from the archive are not applied (`noChmod`, `noMtime`).

Restore is destructive and has no staging or rollback step today: the current state directory is emptied before extraction, so if extraction fails partway, the tenant is left with whatever was extracted up to that point. Take a fresh backup of the current state before restoring over it. Restoring into a staging directory first is part of the planned work in [#18](https://github.com/deputyos/openclawMU/issues/18).

## Inspecting an archive by hand

Because the format is a plain gzipped tar, standard tools work:

```bash
# List the contents without extracting
tar -tzf demo-2026-12-15T10-30-00-000Z.tar.gz

# Extract into a scratch directory to inspect or migrate files
mkdir -p /tmp/demo-restore
tar -xzf demo-2026-12-15T10-30-00-000Z.tar.gz -C /tmp/demo-restore
```

Before restoring an archive you did not just create, check that the tenant ID in the object key and the `tenantId` object metadata match the tenant you intend to restore. There is no checksum to verify against, so integrity checking is limited to the tar and gzip structure itself (`tar -tzf` reading the whole archive without error) plus whatever versioning or checksums your object storage provides.

## Comparison with upstream `openclaw backup`

Upstream OpenClaw has its own backup tooling (`openclaw backup create`, with `--verify` and archive manifests; see the [upstream backups documentation](https://docs.openclaw.ai/install/backups)). The per-tenant format documented here is simpler and separate:

| Aspect             | Per-tenant backup (this page)        | Upstream `openclaw backup`       |
| ------------------ | ------------------------------------ | -------------------------------- |
| Scope              | One tenant state directory           | A whole gateway state directory  |
| Container          | Plain `.tar.gz`, no manifest         | Archive with a manifest          |
| Verification       | None built in                        | `--verify` support               |
| Storage            | Uploaded to S3-compatible storage    | Local archive file               |
| Restore            | Empties the tenant dir, then extracts | Upstream restore flow           |

The distinction matters if tenants become separate upstream gateways (see [#10](https://github.com/deputyos/openclawMU/issues/10)): a per-tenant archive is the tenant directory only, not a full upstream gateway backup. Adding a manifest, verification, and staging restore to the per-tenant format is tracked in [#18](https://github.com/deputyos/openclawMU/issues/18).

## See also

- [Multi-Tenancy overview](index.md)
- [Tenant operations](tenant-operations.md)
