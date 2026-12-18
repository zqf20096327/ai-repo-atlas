# davemessew/AgentFlux

⭐ 298 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/davemessew/AgentFlux) · [官网](https://agentflux.cloud) · 个人维护

**自托管的可视化工作流与 AI Agent 平台，附带可选 CRM**

基于 Docker 自托管的应用，提供可视化工作流编辑器（17 个预配置步骤、8 个模板、JSON 导入导出）、可配置定时任务与重用计划的 AI Agent、本地知识库，以及追踪从询价到付款流程的可选 CRM 看板。支持从屏幕录制与语音生成工作流，内置 Whisper 语音模型；用户通过 Ollama、LM Studio、vLLM 或 OpenAI 兼容端点接入自己的模型服务器。预构建镜像针对 Linux/amd64，CRM 仅含于源码构建，默认单用户无登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化工作流编辑器，17 个预配置步骤与 8 个模板
- AI Agent 支持定时任务与保存计划复用
- 从屏幕录像+语音生成可执行工作流（内置 Whisper 语音服务）
- 可选 CRM 看板（德语界面，passkey 保护）

## 适用场景

- 在自己服务器上编排文档处理与模型调用的自动化流程
- 把操作录屏转为可复用的工作流
- 小团队跟进客户从询价到收款的全过程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Build visual workflows, run AI agents and track customers in the optional **CRM**.
> L20: AgentFlux connects documents, data sources and language models in a visual workflow. Build each step yourself or le
> L29: |**Your own models**|Connect Ollama, LM Studio, vLLM and OpenAI-compatible endpoints.|

## 星数曲线

```mermaid
xychart-beta
    title "davemessew/AgentFlux 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 276 --> 314
    line [279, 285, 301, 311, 310, 309, 305, 304, 302, 301, 300, 299, 298, 297, 299, 298, 298]
```

2026-11-19 279 → 2026-12-18 298（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `832f6d95b1f5` · [字段定义](../../DATASET.md)*
