# Lykhoyda/ask-llm

⭐ 25 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Lykhoyda/ask-llm) · [官网](https://lykhoyda.github.io/ask-llm/) · 个人维护

**让编码助手向其他厂商模型征询第二意见的 MCP 服务器与 CLI**

在编码助手会话内接入另一个厂商的模型做代码评审或计划质疑：宿主（Claude Code/Codex/Cursor 等）通过 MCP 或技能文件调用，提供方复用用户已有的 CLI 登录订阅，无需 API key、无需复制粘贴。运行评审使用只读的 provider 控件，宿主仍是编辑者；调用消耗用户现有订阅配额。Gemini 支持已声明废弃，将于下个大版本移除。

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

- 跨厂商代码评审与计划辩论，复用已有 CLI 登录，无需 API key
- 支持 8 类宿主与 6 类提供方，含本地 Ollama 模型
- Antigravity 自动运行在 OS 沙箱（bubblewrap/sandbox-exec）
- 可选拒绝遥测：不发任何 telemetry

## 适用场景

- 在 Claude Code 里让 Codex 评审暂存的代码改动
- 让另一个模型挑战自己的技术方案假设
- 用本地 Ollama 模型做离线代码评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Second opinions for coding agents.**
> L58: A host is the assistant you work in; a provider is the model you consult.

## 星数曲线

```mermaid
xychart-beta
    title "Lykhoyda/ask-llm 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-12-04 20 → 2027-01-02 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `007a46a0edab` · [字段定义](../../DATASET.md)*
