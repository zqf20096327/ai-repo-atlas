# Sh4r1ock/SoloEngine

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/Sh4r1ock/SoloEngine) · 个人维护 · 中文 README

**低代码可视化平台：拖拽搭建多 Agent 自主循环（Harness）**

开源低代码 Agentic 平台，用户在可视化画布上拖放 Agent 并连线协作关系，运行时画布被拓扑排序编译为 Agent DAG，每个 Agent 共享同一 ReAct 引擎（Think→Act→Observe→Repeat），无预设工作流，决策在运行时动态生成。工具、Skills 与 MCP 采用热插拔与渐进式披露设计以降低 token 消耗。模型接入为 OpenAI/Anthropic 协议适配。通过 git clone 源码启动，Web 控制台配置模型后即可搭建 Agent 团队。限制：需要配置模型 base URL 与 key 才能运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可视化画布编译为可执行 Agent DAG，无需编排代码
- 全 ReAct 架构：Agent 遇阻自动重规划
- 工具/Skills/MCP 热插拔 + 渐进式披露降低 token 消耗
- 模型无关：OpenAI/Anthropic 协议适配多后端

## 适用场景

- 律师拖拽合同审查与检索 Agent 组建法律工作团队
- 营销人员搭建调研、文案、素材 Agent 生成营销方案
- 打包 Agent 团队为可交付产品

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  SoloEngine is the first open-source low-code platform purpose-built for crafting Harness. Drag an Agent onto the ca
> L30: - **Kill WorkFlow** — SoloEngine is fully ReAct-architecture-based. No preset workflows — just Think → Act → Observ
> L33: - **Model-agnostic** — Model access is a row of configuration (name, model, base URL, key) that becomes a runtime r

## 星数曲线

```mermaid
xychart-beta
    title "Sh4r1ock/SoloEngine 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 37
    line [36, 35, 36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `89bb43b3e566` · [字段定义](../../DATASET.md)*
