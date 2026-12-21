# mahakammoonlightstudio-beep/Kertomus

⭐ 12 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/mahakammoonlightstudio-beep/Kertomus) · [官网](https://mahakammoonlightstudio-beep.github.io/Kertomus/) · 组织维护

**本地优先的 AI 聊天与小说写作桌面工作室**

面向 Windows/macOS/Linux 的 Electron + React + SQLite 桌面应用，将模型对话、Story Bible 设定库、三幕大纲板、章节管理与写作统计整合在同一项目窗口中。模型可调用 Agent 工具读写设定与章节，支持 Skill、插件（需逐码审批）、MCP bridge 与自动化。默认数据存本地 SQLite，密钥存 OS 凭据库，无账号与遥测；渲染进程不可开 socket。提供各平台安装包与便携版，Linux 构建有 GPG 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商多模型：每个会话可选不同模型，支持流式回复与逐消息 token 统计
- Story Bible 以结构化记录存储世界观/角色/物品，支持从 Markdown/JSON/CSV 批量导入
- Agent 工具可读取/更新设定、写入章节并保存记忆
- Skill/插件/MCP/自动化四种扩展，均带审批门槛

## 适用场景

- 在单个桌面窗口内管理小说设定、大纲与章节
- 接入自有 API key 或本地模型进行创作对话
- 离线/本地优先环境下写作且数据不出本机

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L7: A free, open-source, local-first AI writing studio for Windows, macOS and Linux.
> L53: |**The model you already pay for**|OpenAI, Anthropic, OpenRouter, Groq, Ollama, LM Studio, or any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "mahakammoonlightstudio-beep/Kertomus 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-21 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `61e161053815` · [字段定义](../../DATASET.md)*
