# nodemode-dev/formAT

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nodemode-dev/formAT) · [官网](https://formai.tools/download/?utm_source=github) · 组织维护

**用自有 API Key 运行的本地聊天与 agent 工作台，替代 Claude Desktop**

FormAT 是 FormAI 系列中的聊天与 agent 工作台应用：以用户自己的 Anthropic API Key（或已登录的 Claude Code）驱动对话，聊天旁生成带版本管理的 artifacts（页面、文档、表格、幻灯片），支持项目共享指令与知识文件、真实终端 dock、技能/插件/定时任务。114 个引擎命令统一注册，窗口、CLI 与 MCP server 调用同一套命令，供 Claude Code、Codex、Cursor 等 agent 通过 MCP 接入。数据与密钥保留在本地，无需账号；Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 114 个引擎命令统一注册，窗口/CLI/MCP server 复用同一命令层
- artifacts 带版本管理，可导出 Word/Excel/PowerPoint/PDF
- 外部 agent 调用默认需窗口内确认（Ask me 审批机制）
- 本地数据文件夹存储，API Key 留在用户电脑

## 适用场景

- 用自有 API Key 在本地窗口使用 Claude 聊天并生成文档/表格/幻灯片
- 把 Claude Code、Codex、Cursor 等 agent 通过 MCP 接入同一工作区
- 按项目组织聊天，共享指令与知识文件

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Chat and agent workspace; Claude chats, artifacts, projects and real terminals on your own key.
> L53:  Providers and formats Chat on the Anthropic API or the Claude Code route · Dictation with ElevenLabs Scribe, OpenA
> L57: 114 engine commands live in one registry; the window, the CLI and the MCP server call the same ones.

## 星数曲线

```mermaid
xychart-beta
    title "nodemode-dev/formAT 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-14", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 13
    line [8, 10, 11, 12, 12]
```

2026-12-03 8 → 2026-12-26 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2e8503943b41` · [字段定义](../../DATASET.md)*
