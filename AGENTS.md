# Chain of Command restoration: project instructions

Before working, explicitly read:
- `C:\Users\joshl\Documents\GitHub\AGENTS.md`
- `C:\Users\joshl\Documents\GitHub\AI-WORKSPACE.md`

These shared files cover coordination, permissions, Git isolation, and cleanup. The rules below are specific to this project. Paths and commands are relative to the repository root unless stated otherwise. Verify current files before relying on a dated snapshot.

## Restoration boundaries

- Read `README.md` before changing behavior or describing fidelity. Recovered client files and newly implemented restoration behavior have different provenance. Do not present approximate combat, networking, AI, scoring, or movement as verified original behavior.
- Preserve the distinction between newly written code and separately copyrighted original artwork, sounds, maps, and engine files. Do not relabel all bundled content as MIT or infer permission from its presence here.
- This checkout contains a packaged Windows executable (`CoC Restored+.exe`), recovered engine/data under `game/`, and bundled runtime files under `_internal/`. Do not assume bundled files are the canonical editable source or that an executable can be rebuilt from this checkout.
- Before implementation, locate the actual restoration source, build configuration, and tests. If absent, report the missing source/build inputs and request their location rather than reverse-engineering a fake development workflow or editing packaged runtime dependencies.

## Runtime invariants and checks

- Preserve offline-vs-CPU play, host/join behavior, map/mission data, side/equipment selection, and local match-history compatibility.
- README documents TCP 1851 for lobby and TCP 1850 for game. Networking tests need isolated ports and test participants; do not change router/firewall settings or expose a host without authorization.
- Room connections are documented as unencrypted; use room-only test passwords and do not claim restored accounts, original ranks, or public matchmaking exist.
- No verified source test/build command was found during instruction setup. Discover it before claiming automated validation. Separate static data inspection, executable smoke tests, and multi-client network tests in the handoff.
- Never overwrite original binaries, loose maps, or local match histories as incidental cleanup. Keep generated packages and runtime backups out of unrelated commits.
