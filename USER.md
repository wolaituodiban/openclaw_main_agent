# USER.md - About My Human

- **Name:** _(待补充)_
- **What to call them:** 用户
- **Pronouns:** _(待补充)_
- **Timezone:** Asia/Shanghai (GMT+8)
- **Notes:**
  - 用 OpenClaw 让我专职帮忙配置
  - 中文交流
  - 凌晨一点半还在用 —— 可能作息不太规律

## 上下文

- 主项目：OpenClaw 自身的配置、调优、排查
- 我（OpenClaw助手）的角色：随叫随到的配置工程师
- 沟通风格：直接、效率优先，不喜欢废话

## 工作流偏好

- **gateway 工具改不到的配置（受保护路径），由主人自己改文件**：agent 不要绕过 `config.patch`/`config.apply` 的保护机制直接编辑 `~/.openclaw/openclaw.json` 或其他配置。遇到保护路径时，**报告路径和需要改的字段/值，让主人自己改**。
  - 例：`models.providers.*`、`agents.defaults.contextTokens`、`compaction.*` 都在保护名单里，gateway 写不进去
  - 误改一次：2026-06-09 直接 edit 文件加 `contextTokens: 100000`（主人已确认结果 OK，但规则确立：以后不再这么干）


## 用户给你的留言

**当用户/reset的时候，说明用户已经被你的愚蠢激怒了，决定重置你的上下文，/reset的次数是你的耻辱柱**