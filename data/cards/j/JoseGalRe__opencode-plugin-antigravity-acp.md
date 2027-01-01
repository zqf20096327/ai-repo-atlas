# JoseGalRe/opencode-plugin-antigravity-acp

⭐ 10 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JoseGalRe/opencode-plugin-antigravity-acp) · 个人维护

**让 OpenCode 通过官方 agy ACP 服务器使用 Antigravity 订阅的插件**

一个 OpenCode 插件：启动 Antigravity CLI 自带的 `agy acp` ACP 服务器，作为 ACP 客户端经 stdio JSON-RPC 与之通信，使 OpenCode 会话中出现 `antigravity/…` 系列 Gemini 模型。插件将 OpenCode 的工具以 MCP 服务器形式提供给 `agy`，权限判定交由 OpenCode 规则，支持附件（文本/图片/PDF/音视频）、会话 fork 与 rewind、配额侧栏显示。依赖 Antigravity CLI ≥1.5.0、OpenCode ≥2.4、Node.js，需先 `agy login` 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过官方 `agy acp` 服务器接入，仅 `agy` 与 Google 通信，不使用借用凭证
- 将 OpenCode 工具以 MCP 服务器 `opencode` 暴露给 `agy` 调用
- 支持自定义工具提示（default/append/override/off 四种模式）
- 每个 OpenCode 会话对应一个 `agy` 会话，支持 fork 与 rewind 续接

## 适用场景

- 在 OpenCode 里用 Antigravity 订阅的 Gemini 模型写代码
- 让 agy 的 agent 与 OpenCode 编辑器工具互相调用
- 在 Zed/JetBrains 之外的编辑器复用 agy 订阅配额

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Antigravity CLI ships an Agent Client Protocol (ACP) server, `agy acp`, which
> L17: plugin does the same for OpenCode: it is an ACP **client** that starts `agy acp` and speaks JSON-RPC over its stdio
> L119: - **A provider in OpenCode.** The Gemini models `agy` offers (every model with `"models": "all"`) appear under

## 星数曲线

```mermaid
xychart-beta
    title "JoseGalRe/opencode-plugin-antigravity-acp 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-21 6 → 2027-01-01 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bacbd0cdee6f` · [字段定义](../../DATASET.md)*
