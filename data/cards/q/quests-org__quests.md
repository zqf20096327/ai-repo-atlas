# quests-org/quests

⭐ 470 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/quests-org/quests) · [官网](https://quests.dev) · 组织维护

**本地运行的开源应用构建器：用任意 LLM 生成并运行应用**

Quests 是基于 Electron 的桌面应用构建器，用户接入自己的 AI provider API key（BYOK），在本地构建并运行全栈应用。内置 coding agent 进行针对性编辑与实时 lint，支持多项目并行、内置版本控制与恢复、应用导出到任意环境运行，并提供 evals 比较多模型输出。支持自定义 OpenAI 兼容 provider 与多实例。提供 macOS/Windows/Linux 安装包，也可通过 pnpm monorepo 从源码开发。注意团队已转向独立应用 Instrument，Quests 的下载与源码仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 OpenAI、Anthropic、Google、Ollama 等 20+ provider
- 本地构建并运行全栈应用，支持多项目并行
- 内置版本控制、恢复与 evals 模型输出对比
- React/Angular/Astro/Svelte 等开源模板发现页

## 适用场景

- 在本地用自然语言生成全栈应用并直接运行
- 对比多个模型在同一 prompt 下的应用产出
- 导出应用部署到任意环境

## 场景标签

`编码 Agent` `代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L6:  The open-source app builder that builds and runs apps on your computer using any LLM.
> L17: - 💻 Desktop app - Apps are built and run locally on your machine
> L43: - **@quests/ai-gateway** - Local AI gateway for the coding agent and user-built apps

## 星数曲线

```mermaid
xychart-beta
    title "quests-org/quests 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-21", "2026-12-23"]
    y-axis "stars" 467 --> 472
    line [468, 469, 470, 471, 470, 470]
```

2026-11-24 468 → 2026-12-23 470（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0893ba20a819` · [字段定义](../../DATASET.md)*
