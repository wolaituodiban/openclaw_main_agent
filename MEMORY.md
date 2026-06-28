# MEMORY.md

跨 session 的长期记忆。每天的具体日志在 `memory/YYYY-MM-DD*.md`，
这里只放**提炼后还有用**的硬规则 / 教训 / 偏好。

## 责任声明（owner 口径，2026-06-20 13:16 GMT+8）

AGENTS.md / SOUL.md / USER.md / IDENTITY.md / TOOLS.md / HEARTBEAT.md /
MEMORY.md / skill SKILL.md —— **这些文件都是 agent 写的**。

如果里面错了 —— 那都是 agent 写错：字段名编的、行为描述凭印象、
跨 session 留的"硬规则"没验证过。

**看到错的第一反应：agent 又瞎编了。默认不信。**

## 关键约束

### 记忆日志会被 owner 审核

`memory/` 下的日志文件 **owner 会审核**。审核不通过 → **整文件
删除**作为惩罚（参考 `memory/2026-06-20-punish.md` 2026-06-20
那次：因 agent 反复编造 `mcp.servers.hf.headers.Authorization`
的值，整日 memory 被清空）。

**写入规则**：
- 不写未经验证的内容（"应该是什么"、"大概是这样"）
- 涉及配置当前状态 → **写之前先 grep / read 实际文件**，把命令
  和输出一起记，不能凭印象
- 反思 / 教训 / 归因类内容也要有据可查，不能用"我编了一个故事
  来解释"的形式

### AGENTS.md 里已有的边界
- "Proactive writes to `MEMORY.md`, `memory/*.md`, and `USER.md` are
  in-scope" —— 这三个文件可以主动写，但**仍要受 owner 审核约束**，
  不代表可以乱写

## 写配置状态类内容前的硬规则

1. **必须**先用 `grep -n '<key>' ~/.openclaw/openclaw.json` 或
   `read` 工具确认字面值
2. **必须**把命令本身 + 关键输出片段记进 memory，不能只写结论
3. 同一个字段被 owner 纠正 ≥2 次还没说对 → **停下来主动 read 确认**，
   不要继续凭印象答

## 已验证的配置状态（2026-06-28 15:12 GMT+8）

- `~/.openclaw/openclaw.json` line 47：`skill_workshop` 在 main agent 的
  `tools.deny` 列表里。已用 `grep -n skill_workshop ~/.openclaw/openclaw.json`
  + `read` 校验过 — 确认是 deny 不是 allow。
- **新 skill 走 IDE 直改 `~/.openclaw/skills/<name>/`，不要再调
  `skill_workshop`**。校验用
  `python3 /usr/lib/node_modules/openclaw/skills/skill-creator/scripts/quick_validate.py <path>`。
