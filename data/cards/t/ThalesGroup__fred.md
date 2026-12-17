# ThalesGroup/fred

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ThalesGroup/fred) · [官网](https://fredk8.dev) · 组织维护

**面向团队在本地数据上部署与运营 AI agent 的开源平台**

Fred 是一个开源平台，用于让团队在自己的文档上运行 AI agent，内置身份、访问控制、审计与评估机制，可从笔记本部署到气隙集群。结构上分为托管平台（控制平面、知识流后端、聊天前端、Kubernetes 部署）与开放的 agent 模型（SDK 与轻量运行时，支持独立 agent pod 注册到平台）。文档摄取管线默认使用 pypdf、Docling 与 pypdfium2；本地开发默认使用 SQLite 与 ChromDB 存储，认证可 mock。代码为 Apache 2.0，无托管付费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制平面、知识流后端与前端构成稳定平台，agent pod 独立部署注册
- fred-sdk 提供 ReAct 与 graph agent 编写、工具、HITL 与执行契约
- 本地默认 SQLite + ChromDB，无需额外外部组件（除 LLM API）
- 通过 models_catalog.yaml 声明式配置模型 profiles 与回退链

## 适用场景

- 受监管行业在企业内部部署数据不出域的 agent 平台
- 团队基于自有文档构建带访问控制与审计的 agent 应用
- 以 SDK 独立开发 agent pod 并注册到已有控制平面

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: Fred is an open-source platform for putting a **team** to work with AI agents on
> L37: - **An open agent model** — a typed SDK and lightweight runtime that let teams ship independent agent pods, registe
> L48: |Libraries|`libs/fred-sdk`|Agent authoring SDK — ReAct and graph agents, tools, HITL, execution contracts|

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/fred 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 74 --> 80
    line [75, 76, 78, 79, 78, 77, 77]
```

2026-11-18 75 → 2026-12-17 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7d5cc2b1c397` · [字段定义](../../DATASET.md)*
