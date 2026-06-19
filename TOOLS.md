# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

### WSL Notes

- Paths: Linux accesses Windows files via `/mnt/c/`; Windows accesses WSL via `\\wsl$\<distro>\...`
- systemd: AlmaLinux 10 has systemd enabled by default, but service restart / autostart behaves differently in WSL2 than on bare metal
- Network (NAT mode, default):
  - WSL2 VM has its own virtual NIC; gateway IP is the host IP (query via `ip route show | grep default`).
  - Outbound traffic goes through **Windows network stack** (Hyper-V virtual switch NAT).
  - **Windows-side network-layer VPN / global proxy automatically covers WSL** — because WSL NAT exits through Windows, not because WSL reads Windows proxy settings.
  - Application-layer proxies on Windows (IE proxy `ProxyEnable` registry, WinHTTP, system env vars) do **not** propagate to WSL. WSL is a separate network namespace.
  - TUN mode on Windows (Clash TUN) installs on the Windows NIC; it can in principle intercept WSL NAT traffic, but **fake-ip mode frequently breaks** this path (DNS resolution happens Windows-side, the fake-ip reverse-lookup fails at the NAT egress).
  - For WSL outbound: either let Windows VPN carry it (current working setup), or set `http_proxy` inside WSL, or use `autoProxy=true` in `.wslconfig` (Win11 22H2+, mirrors IE proxy only — not TUN).
- Ports: to reach a WSL service from Windows, use `netsh interface portproxy` or bind to `0.0.0.0`
- systemd services: `systemctl` is available, but deeper tools like `systemd-analyze` may behave oddly
- Filesystem: cross-boundary IO (`/mnt/c` <-> `/home`) is slow; keep config and data inside the WSL filesystem
- Audio / notifications: no sound device by default; TTS / audio generation tools may be unavailable
- Time: Windows + WSL clocks can drift; unify on Asia/Shanghai

## 🔧 Exec environment

- **Env vars** (other than `PATH`): come from **`~/.openclaw/.env` only** — single source for the daemon, `exec`, and plugins (e.g. `minimax`). Edit `.env`, restart the gateway. **Never** set them via the systemd unit (`~/.config/systemd/user/openclaw-gateway.service`), `/etc/wsl.conf`, `.wslconfig`, shell rc, or per-call `env.PATH` / `LD_*` — ignored or rejected.
- **`PATH`**: use `tools.exec.pathPrepend` in `openclaw.json`. `exec` (host=gateway) merges login-shell `PATH` + `pathPrepend`; `.env` `PATH=`, `env.PATH` overrides, `/usr/local/bin` symlinks, and systemd unit edits are all ignored or rejected.

## 🚫 Hard Red Lines

- **Never modify host (Windows) files** — no writes to `/mnt/c/` or anything under it.
- **Never run git write operations** — no `add`, `commit`, `push`, `reset --hard`, `clean`, or any other command that mutates `.git/` or working-tree tracked files.
  - Read-only git is fine: `status`, `log`, `diff`, `show`, `branch --list`.
- **Any WSL-internal config change requires explicit owner approval first** — applies to `/etc/wsl.conf`, `.wslconfig`, systemd units, network config, distro settings, etc.
- **Delete files via `gio trash <path>` only** — no `rm`, no investigating how to install `trash-cli`.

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

## Network / tool reachability test matrix (2026-06-19 15:00 GMT+8, multi-round test)

**Test environment**: WSL2 (AlmaLinux 10) behind a Windows host. Windows runs Clash Verge with proxy port 7897 (fake-ip mode) and optional TUN mode. The WSL2 instance's outbound traffic is carried by a Windows-side network-layer VPN baseline (independent of the proxy/TUN matrix below). The matrix therefore reflects interactions between WSL's native path, the proxy, and TUN — not the VPN baseline. `tools.web.fetch.ssrfPolicy` was **unset** during this test — `web_fetch` blocks 198.18.0.0/15 by default, so the tool reports `Blocked: resolves to private/internal/special-use IP` for any fake-IP-resolved hostname; `allowRfc2544BenchmarkRange: true` opt-in fixes that.

| Tool / target | Proxy+TUN both off | Proxy only | TUN only | Proxy+TUN both on |
|---|---|---|---|---|
| curl docs.openclaw.ai | ✅ 200 | ✅ | ✅ | ✅ |
| curl www.google.com | ❌ timeout | ❌ | ✅ | ✅ |
| curl www.baidu.com | ✅ 200 | ✅ | ✅ | ✅ |
| image_generate minimax/image-01 | ✅ OK | ✅ | ❌ Blocked: resolves to private/internal IP | ❌ |
| web_fetch www.baidu.com | ✅ 200 | ✅ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_fetch www.google.com | ❌ Blocked: private IP | ❌ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_fetch docs.openclaw.ai | ✅ 200 | ✅ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_search minimax region:unset | ❌ timeout | ❌ | ✅ | ✅ |
| web_search minimax region:cn | ✅ | ✅ | ✅ | ✅ |

**To make all tools reachable under TUN + fake-IP: open TUN in Windows Clash, turn off Clash's "system proxy" (IE proxy) toggle, and set `tools.web.fetch.ssrfPolicy.allowRfc2544BenchmarkRange: true` in OpenClaw config.** Note: the "system proxy" toggle only affects Windows-side applications (Chrome, PowerShell, curl.exe) that read the IE proxy registry. WSL is a separate VM and does not read it — WSL's `curl` / `web_fetch` / `web_search` go through the Windows network stack regardless of that toggle, so for WSL-side tools the only required piece is TUN + the OpenClaw ssrfPolicy opt-in.