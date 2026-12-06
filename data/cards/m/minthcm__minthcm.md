# minthcm/minthcm

⭐ 440 · PHP · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/minthcm/minthcm) · [官网](https://minthcm.org/) · 组织维护

**开源 HCM 平台：企业以 AI Agent 驱动 HR 流程并保有数据主权**

基于 SugarCRM CE 与 SuiteCRM 代码重构的开源人力资本管理系统，覆盖招聘、入离职、员工档案、考勤、请假、绩效、组织架构、资源预订、报表分析等 HR 功能，并提供 iOS/Android 移动端。AI 相关机制包括：原生 MCP/WebMCP 接口把 HR 数据接入兼容的 AI agent、A2A 多 agent 编排、内置开箱即用的 AI agent 与自定义 agent 支持，模型与供应商不锁定（OpenAI/Anthropic/Mistral/本地 Llama 等）。依赖 Apache2、PHP 8.2、MySQL/MariaDB、ElasticSearch，采用 AGPL v3，宣称无企业专属闭源分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP/WebMCP 接口将 HR 数据与流程接入任意 MCP 兼容 AI agent
- A2A 多 agent 工作流编排与内置 AI agent
- LLM-agnostic：支持 OpenAI、Anthropic、Mistral、本地 Llama 等
- AGPL v3 单一开源许可，可本地/云/混合部署

## 适用场景

- 为复杂 HR 流程的企业搭建可定制的开源人力资本管理系统
- 在自有基础设施上部署接入 AI agent 的招聘或员工生命周期平台
- 构建内部 HR copilot 与自动化 HR 工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: minthcm.org is an **open-source, AI-native HCM platform** designed for **Agentic Engineering**.
> L44: - 🔗 MCP / WebMCP — connect HR data and processes to any MCP-compatible AI agent
> L47: - 🧠 Built-in AI agent — ready to use out of the box

## 星数曲线

```mermaid
xychart-beta
    title "minthcm/minthcm 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 436 --> 442
    line [439, 437, 438, 439, 438, 439, 440, 441, 440, 440]
```

2026-11-06 439 → 2026-12-06 440（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9d99abfe0e8f` · [字段定义](../../DATASET.md)*
