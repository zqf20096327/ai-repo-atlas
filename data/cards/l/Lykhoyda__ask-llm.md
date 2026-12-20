# Lykhoyda/ask-llm

⭐ 22 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Lykhoyda/ask-llm) · [官网](https://lykhoyda.github.io/ask-llm/) · 个人维护

**让编程助手向其他厂商模型征询第二意见的 MCP server 与 CLI**

以 MCP server 和 CLI 形式接入 Claude Code、Codex、Cursor 等编程助手，复用用户已登录的其他厂商 CLI/账号调用 Codex、Claude、Grok、Ollama 本地模型等做代码审查或计划辩论，无需 API key 或复制粘贴。Setup 自动配置宿主连接与工作流，支持 opt-in 的逐编辑 pairing 与只读审查控制；要求 Node.js 24+，并须自行安装并登录各 provider。Gemini 支持已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商模型互审：在一个助手中调用另一厂商已登录的模型
- npm 一键 setup 自动检测并配置多个宿主与工作流
- 审查使用只读 provider 控制，宿主仍为编辑者
- Ollama 支持本地模型，无遥测

## 适用场景

- 让另一厂商的模型审查我已暂存的代码改动
- 让其他模型挑战并质疑我的技术方案假设
- 在开发会话内获得第二意见而不切换工具或粘贴代码

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: For individual developers and small teams who already use a coding assistant and pay for another model subscription:
> L18: You need Node.js 24+ on Linux or macOS. Before your first review, both your coding assistant (for example Claude Co
> L73: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "Lykhoyda/ask-llm 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [21, 20, 21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5ae1dd1f275f` · [字段定义](../../DATASET.md)*
