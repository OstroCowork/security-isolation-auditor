# Changelog

All notable changes to `security-isolation-auditor` (**Security & Sandbox Auditor**) are documented in this file.

## 1.0.0

- Initial baseline release of **Security & Sandbox Auditor** (`security-isolation-auditor`).
- Configured **Principal Application Security Engineer** persona (`PROMPT.md`) for zero-trust reviews across SQL queries, file-path sandboxes, IPC channels, secrets vaulting, auth flows, and plugin isolation boundaries.
- Set execution profile to strict `read_only` mode (`reasoning` model tier, `auto` policy) with `security_report` handoff contract and static skill `secure-api-and-sql-guard`.
- Enforced Layer-A read-only security policy stripping `write_file`, `edit_file`, and `run_command` at runtime.
