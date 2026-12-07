# Changelog

## Unreleased

### Upgrade notes (action needed)

- **Tagged runs run more tasks.** The role's dynamic `include_tasks` (plugin sync, rolling restart batches) now carry `apply:` tags, so `--tags elasticsearch_plugins` also runs the sync tasks and `--tags elasticsearch_service` runs the whole batch loop, instead of silently skipping the nested files.
- **FIPS mode enforces keystore password strength.** `elasticsearch_keystore_password` (and the bootstrap password used with it) must be at least 14 characters when `elasticsearch_fips_mode: true`, because FIPS crypto policy rejects passwords of 0–7 characters outright.

### Added

- `--check` completes end to end: read-only cluster, license, security and ingest `uri` GETs execute in check mode, mutating probes and the rolling restart are skipped with the plan still shown, and the FIPS key-file slurp is read outside check mode.
- The FIPS preflight reads the private key file when `key.path` is set and rejects an encrypted (`Proc-Type: 4,ENCRYPTED`) PEM, which Elasticsearch cannot load without a passphrase prompt.
- Preflight type assertions for every list- and dict-typed variable, so a string where a list belongs fails at once instead of deep inside a template.
- Keystore cleanup now removes the security auto-configuration entries and any stale role-managed secret — the AD bind password of a disabled or renamed realm, the TLS key passphrases of a replaced unencrypted key — that is no longer in the desired set.
- Auto-derived `discovery.seed_hosts` entries are bracketed automatically when they are bare IPv6 literals (`2001:db8::1` renders as `[2001:db8::1]:9300`).
- systemd drop-in values are JSON-escaped, so backslashes and quotes in paths survive.
- `daemon_reload` is applied when starting Elasticsearch after an offline package install.

### Fixed

- The fapolicyd refresh helper invokes `python3` via an argv list instead of relying on shell quoting.
- Every mutating `command` task declares `changed_when`, and `no-changed-when` was dropped from the lint `warn_list`, so idempotence runs report truth.
- Removing the post-bootstrap seed file reports `changed` only when the file was actually there.
- Molecule bring-up: `prepare.yml` keeps a working resolver and picks the DHCP DNS in the default route's subnet instead of pinning `/etc/resolv.conf` to the retired `.1` gateway.
- README corrections: managed resources are hashed with SHA-256 (not SHA-1), the EL8 fallback template row that the scenario no longer uses is gone, and the tag list matches the role's actual tags.
- Example requirements and README now list the collections the role really needs (`community.general`).
