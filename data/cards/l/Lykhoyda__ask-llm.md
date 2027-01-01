# Lykhoyda/ask-llm

⭐ 24 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Lykhoyda/ask-llm) · [官网](https://lykhoyda.github.io/ask-llm/) · 个人维护

**让编码助手调用其他厂商模型做代码评审与方案辩论的 MCP 服务/CLI**

Ask LLM 是一个 MCP server 与 CLI，运行在用户已有的编码助手（host）内，把请求路由到另一厂商的模型（provider）以获取代码评审或方案质疑的「第二意见」。复用用户已有的订阅账号（CLI 认证），无需 API key；setup 自动注册到各 host，评审以只读方式运行，宿主助手仍是编辑者。要求 Node.js 24+（Linux/macOS），需自行安装并登录各 provider CLI；Gemini 支持已标记弃用。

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

- 复用已有订阅账号咨询其他厂商模型，无需 API key
- 支持 8 种 host（Claude Code/Codex/Cursor/Gemini CLI 等）的自动 setup 与工作流安装
- 评审以只读 provider 控制运行，Antigravity 自动进入 OS 沙箱
- 可选 opt-in 的 pair review 提供逐编辑持续反馈

## 适用场景

- 让另一个厂商的模型评审我的暂存代码改动
- 让不同模型挑战我的技术方案假设
- 通过本地 Ollama 模型做不消耗云配额的评审

## 场景标签

`代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Get a second opinion on your code or plan, inside your coding assistant, using the model subscriptions you already h
> L7: For individual developers and small teams who already use a coding assistant and pay for another model subscription:
> L58: A host is the assistant you work in; a provider is the model you consult.

## 星数曲线

```mermaid
xychart-beta
    title "Lykhoyda/ask-llm 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-16", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-12-03 20 → 2027-01-01 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bc33897c17be` · [字段定义](../../DATASET.md)*
