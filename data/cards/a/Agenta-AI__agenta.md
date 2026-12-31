# Agenta-AI/agenta

⭐ 5,025 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Agenta-AI/agenta) · [官网](http://www.agenta.ai) · 组织维护

**团队构建与运行 AI agent 的开源工作区**

开源的 agent 工作区：用户通过聊天描述工作来构建专用 agent，连接 Slack、Telegram、WhatsApp Business 等渠道，并支持定时或事件触发的自动化运行。关键机制包括每 agent 的工具权限控制、会话级沙箱隔离、运行轨迹与成本追踪、agent 间互调与技能库管理。可通过模型订阅（Claude/ChatGPT）计费或接入托管/自托管模型（含 Ollama）。支持云端使用或自托管，MIT 许可，面向技术与非技术团队成员协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过聊天构建 agent，支持 Slack/Telegram/WhatsApp 渠道交互
- 定时与事件触发的自动化运行，附运行历史与轨迹审计
- 每 agent 独立沙箱与工具读写权限控制，模型凭据对 agent 不可见
- MCP 与 Composio 集成（1,000+ 应用），agent 可自建技能与互调协作

## 适用场景

- 为 IT 运维、GTM、HR、法务等团队构建共享的自动化 agent
- 让 agent 在 Slack 等团队聊天工具中被直接使用
- 定时执行竞品追踪、销售线索调研等周期性工作
- 自托管并使用自有模型与数据运行 agent

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L59: Agenta is an open-source workspace where you build specialized agents that automate and augment your work.
> L103: 3. **Controllable, with you in the loop.** You set exact permissions per agent: which tools it can use, and whethe
> L166: These coding agents provide the execution layer that plans work and uses tools. Agenta adds the shared workspace a

## 星数曲线

```mermaid
xychart-beta
    title "Agenta-AI/agenta 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4943 --> 5032
    line [4950, 4954, 4958, 4961, 4964, 4970, 4972, 4980, 4987, 4992, 4991, 4992, 4990, 4994, 4996, 5000, 5003, 5004, 5008, 5011, 5012, 5011, 5013, 5016, 5020, 5025]
```

2026-12-01 4,950 → 2026-12-31 5,025（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `aae96a83c036` · [字段定义](../../DATASET.md)*
