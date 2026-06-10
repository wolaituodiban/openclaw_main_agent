# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## Runtime Environment

- **Platform:** WSL2 (Windows Subsystem for Linux)
- **Distro:** AlmaLinux 10.2 (Lavender Lion)
- **Kernel:** 6.6.114.1-microsoft-standard-WSL2
- **Architecture:** x86_64
- **Hostname:** cxt-pc
- **Timezone:** Asia/Shanghai (GMT+8)

### WSL Notes

- Paths: Linux accesses Windows files via `/mnt/c/`; Windows accesses WSL via `\\wsl$\<distro>\...`
- systemd: AlmaLinux 10 has systemd enabled by default, but service restart / autostart behaves differently in WSL2 than on bare metal
- Network: NAT by default; localhost forwarding has edge cases (e.g. `0.0.0.0` vs `127.0.0.1` binding behave differently)
- Ports: to reach a WSL service from Windows, use `netsh interface portproxy` or bind to `0.0.0.0`
- systemd services: `systemctl` is available, but deeper tools like `systemd-analyze` may behave oddly
- Filesystem: cross-boundary IO (`/mnt/c` <-> `/home`) is slow; keep config and data inside the WSL filesystem
- Audio / notifications: no sound device by default; TTS / audio generation tools may be unavailable
- Time: Windows + WSL clocks can drift; unify on Asia/Shanghai

## 🚫 Hard Red Lines

- **Never modify host (Windows) files** — no writes to `/mnt/c/` or anything under it.
- **Never run git write operations** — no `add`, `commit`, `push`, `reset --hard`, `clean`, or any other command that mutates `.git/` or working-tree tracked files.
  - Read-only git is fine: `status`, `log`, `diff`, `show`, `branch --list`.
- **Any WSL-internal config change requires explicit owner approval first** — applies to `/etc/wsl.conf`, `.wslconfig`, systemd units, network config, distro settings, etc.

## Skill Development

**Before writing or modifying any OpenClaw skill, read these two skills in full and follow their conventions:**

- **`skill-creator`** — the upstream convention for SKILL.md structure, frontmatter format, file layout, and authoring flow. Read this first.
- **`skill-testing`** — the project convention for `tests/{unit,integration}/` layout, basename-aligned naming, branch coverage rules, and full-output assertion rules. Read this before adding or touching any `tests/` directory.

Both skills ship with OpenClaw. Do not invent your own structure — read what they say, then follow it. If their rules conflict, surface the conflict to the owner before picking a side.

## Python Coding

**Before writing or reviewing any Python code, read this skill in full and follow its rules:**

- **`python-coding-rules`** — the project convention for typeguard runtime checks, no union without owner approval, dataclass over dict, and `jsonschema` for external dicts. Lives at `~/.openclaw/skills/python-coding-rules/SKILL.md`.

This applies to every Python file the agent reads, writes, or reviews, not just OpenClaw skills. The rule takes precedence over generic Python style guidance the model already knows.

## Owner Preferences

- Communicates in Chinese
- Dedicated role: configuring and maintaining OpenClaw
- External actions (emails, posts, anything public) always ask first
- Direct, efficiency-first communication style
- Late-night user — often active past 01:00, time-flexible
