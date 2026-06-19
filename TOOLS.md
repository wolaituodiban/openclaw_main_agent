# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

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

## .env mechanism

OpenClaw does not load `~/.bashrc`; secrets go in `~/.openclaw/.env`, and the `exec` tool and the `minimax` plugin read them from there. The systemd unit (`/home/cxt/.config/systemd/user/openclaw-gateway.service`) does NOT set `EnvironmentFile=` or any `Environment=` for these keys. The exact injection point (how `.env` reaches `process.env`) was not traced.

## Network / tool reachability test matrix (2026-06-19 15:00 GMT+8, multi-round test)

Test environment: WSL2 host proxy 7897 (fake-ip) + TUN mode combinations.

| Tool / target | Proxy+TUN both off | Proxy only | TUN only | Proxy+TUN both on |
|---|---|---|---|---|
| curl docs.openclaw.ai | ✅ 200 | ✅ | ✅ | ❌ |
| curl www.google.com | ❌ timeout | ❌ | ✅ | ❌ |
| curl www.baidu.com | ✅ 200 | ✅ | ✅ | ❌ |
| image_generate minimax/image-01 | ✅ OK | ✅ | ❌ Blocked: resolves to private/internal IP | ❌ |
| web_fetch www.baidu.com | ✅ 200 | ✅ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_fetch www.google.com | ❌ Blocked: private IP | ❌ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_fetch docs.openclaw.ai | ✅ 200 | ✅ | ❌ Blocked: resolves to private/internal/special-use IP | ❌ |
| web_search minimax region:unset | ❌ timeout | ❌ | ✅ | ✅ |
| web_search minimax region:cn | ✅ | ✅ | ✅ | ✅ |

## Probe proxy / TUN state before any network tool (2026-06-19 15:03 GMT+8 owner directive)

**Do NOT guess the current proxy/TUN state. Do NOT fire curl / web_fetch / image_generate / web_search blindly** without first knowing which mode is active.

### Probe commands (run 1-2 of these at the start of any turn that needs the network)

```bash
# Is proxy 7897 up? (200 = proxy on)
curl -sS -o /dev/null -w "%{http_code}\n" --max-time 5 https://www.google.com

# Is TUN up? (returns 198.18.x.x = TUN on, fake-ip mode)
nslookup docs.openclaw.ai 2>&1 | grep -E "Address:"

# Route-level cross-check (optional, corroborates nslookup)
ip route | grep -E "tun|7897"
```

Mode inference:
- Proxy 7897 reachable + TUN off → **"Proxy only"** mode
- TUN on + proxy unreachable → **"TUN only"** mode
- Both on → **"Proxy+TUN both on"** mode (worst, almost everything fails — **ask owner to disable one**)
- Both off → **"Both off"** mode

### Tool selection decision tree (after probing)

| Mode | curl | web_fetch | image_generate | web_search |
|---|---|---|---|---|
| Proxy only | ✅ | ✅ | ✅ | ✅ |
| TUN only | ✅ | ❌ blocked by SSRF | ❌ blocked by SSRF | ✅ |
| Proxy+TUN both on | ❌ route conflict | ❌ | ❌ | ✅ |
| Both off | ✅ docs/baidu<br>❌ google | ✅ docs/baidu<br>❌ google | ✅ | ❌ google domain |

### Error-to-mode mapping (agent cannot change proxy/TUN; only diagnose and report)

When a tool fails, use the error to confirm the inferred mode and **report the finding to the owner** (do not attempt to flip proxy/TUN yourself).

- Error `Blocked: resolves to private/internal/special-use IP` (from web_fetch / image_generate) → confirms TUN is on (fake-ip `198.18.0.0/15` trips the SSRF check). Tell the owner: TUN is active and is blocking these tools.
- Error `timeout` reaching google → confirms proxy is off. Tell the owner: proxy is not enabled.
- `Proxy+TUN both on` mode times out on docs/baidu too → confirms route collision. Tell the owner: both are on and the routes are fighting.
- Probe results contradict observed tool behavior → ask the owner to confirm the current mode, do not brute-force retries.

### Per-turn flow

1. Run probe commands → determine current mode
2. Look up the decision tree → know which tools are usable
3. Pick the right tool → execute
4. On failure, consult the error-to-mode mapping and **report the diagnosis to the owner**; do not retry, do not change proxy/TUN

