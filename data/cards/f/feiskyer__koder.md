# feiskyer/koder

⭐ 99 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/feiskyer/koder) · 个人维护

**面向开发者的终端 AI 编码助手（Python TUI 运行时）**

Koder 是一个实验性的开源终端 AI 编码助手：提供流式 TUI、SQLite 持久会话、目标与定时循环、仓库感知工具、技能/插件/MCP 扩展、沙箱权限与多 agent 协作。通过 KODER_* 通用环境变量与 LiteLLM 路由接入多家模型提供商，支持订阅 OAuth 登录。状态为 Alpha，定位为探索 agentic coding 系统的学习型项目；需要 Python 3.11+ 与模型凭证，运行时状态存储在本地路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式 TUI：slash 命令、shell 模式、文件提及、历史搜索与语音输入
- 多提供商模型路由：通用 KODER_* 变量、自定义 base URL、OAuth 订阅登录、LiteLLM 100+ 提供商
- 持久会话与目标：SQLite 会话、token 预算、cron 定时循环、resume/rewind
- 扩展机制：skills、verifier skills、plugins、MCP servers、channels

## 适用场景

- 在终端里让 AI 读取仓库、修复失败的测试并执行验证
- 对当前 diff 做正确性或安全审查并生成提交说明
- 用命名会话在项目间保持长期上下文并恢复之前的工作
- 通过后台 subagent 与本地团队并行委派任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Koder is an experimental, open-source AI coding assistant for the terminal. It combines a streaming TUI, persistent 
> L27: - Bring your own model: OpenAI, Anthropic, Google/Gemini, GitHub Copilot, Azure, OAuth-backed subscriptions, OpenRo
> L85: Requirements: Python 3.11 or newer and a model provider credential or subscription login.

## 星数曲线

```mermaid
xychart-beta
    title "feiskyer/koder 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 94 --> 100
    line [95, 96, 97, 98, 99, 99]
```

2026-11-27 95 → 2026-12-26 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `911baee3391b` · [字段定义](../../DATASET.md)*
