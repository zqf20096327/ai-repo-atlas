# patil-shubham-dev/AgenticStudio

⭐ 25 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/patil-shubham-dev/AgenticStudio) · 个人维护 · 中文 README

**开源桌面 AI 工作区：复刻 Claude Desktop 界面并接入自选模型**

以 Electron + React 构建的 macOS 桌面应用，按 1:1 方式复用 Claude Desktop 官方界面组件（侧栏、composer、转录、任务列表、会话栏等），并通过一个 harness 层驱动用户选择的其他模型核心：内置 DeepSeek Harness，另支持 Codex、Kimi、Qwen、MiniMax、Gemini、OpenCode、ZCode、MiMo 或任意 OpenAI 兼容端点。保留权限模式、计划、侧聊、动态工作流、终端、MCP、skills、plugins 等功能。不使用 Claude 账号，费用直接付给所选模型提供商；设置与历史保存在本机。需要 Apple silicon Mac 与 Node.js 22.19+，从源码构建；构建依赖仓库外的 reference/ 资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复刻 Claude Desktop 界面与功能（权限模式、MCP、skills、plugins、hooks 等）
- 可切换模型核心：内置 DeepSeek Harness 及多种模型、任意 OpenAI 兼容端点
- 设置与会话数据保留在本机，仅对话内容发送到所选提供商
- 提供 new/old 两个版本的完整源码树

## 适用场景

- 在 macOS 上使用 Claude Desktop 同款界面但接入自己的模型 API
- 直接向 DeepSeek 等提供商付费，不依赖 Claude 账号
- 在同一桌面工作区使用 MCP、skills、动态工作流等 Agent 功能

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: The official Claude Desktop Code interface, recreated 1:1. Not a look-alike: the components are sliced out of the o
> L20: - **Your AI**: DeepSeek Harness (built in), Codex, Kimi, Qwen, MiniMax, Gemini, OpenCode, ZCode, MiMo, or any OpenA
> L56: You need a Mac with Apple silicon, Node.js 22.19 or newer (`brew install node`) and an API key for your provider (D

## 星数曲线

```mermaid
xychart-beta
    title "patil-shubham-dev/AgenticStudio 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [27, 26, 25, 25]
```

2026-12-04 27 → 2027-01-02 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aa164b92eaf2` · [字段定义](../../DATASET.md)*
