# Hardware Lab repository instructions

Each project remains isolated under `projects/`. Follow its nearest scoped
`AGENTS.md`, hardware restrictions, build targets and license notices.

## QA workspace and storage policy

- Reuse the registered managed checkout, compatible incremental build directories, host SDKs, package-manager stores and browser cache. Do not mix incompatible board or toolchain configurations.
- Never create per-test checkout clones or archive complete QA workspaces, including after failed tests. Do not retain copies of `.git`, dependency trees or reproducible builds as routine QA evidence.
- Keep exact source SHA, selected checks, outcome, necessary diagnostics and unique unpublished work. Remove only disposable test outputs after descendants exit and durable evidence exists.
- Preserve board-specific release firmware, calibration, measurements, hardware captures and explicitly authorized rollback state. Never clean active owner work or modify unrelated projects.
- Use targeted project checks. No extra cache manager, archive manager or scheduled cleanup service.
