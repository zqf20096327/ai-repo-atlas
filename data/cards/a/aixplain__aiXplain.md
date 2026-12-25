# aixplain/aiXplain

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/aixplain/aiXplain) · 组织维护

**Python SDK：把 AI Agent 描述后一键部署为可调用的 API**

面向 Python 开发者的 Agents SDK：用 Python 描述 Agent，调用 .save() 即部署为 API，可通过 REST 从任意语言调用，按使用付费。接入 1,000+ 模型与工具（网页搜索、Slack、Gmail、MCP 服务器、自定义 Python），支持预算上限（成本/时长/步数）、Inspectors 步骤检查（含 LLM judge）、运行元数据查看。部署方式分 Cloud（平台托管）、On-prem（含气隙环境）与本地运行；另提供 Koder 工具和 Claude Code 插件辅助构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .save() 即部署，无需管理服务器/容器/队列
- 一个 API key 接入 1,000+ 模型、工具与集成
- 预算限制与 Inspectors 检查每次运行的输入、步骤与答案
- 支持 Cloud/On-prem（含气隙）/本地三种部署方式

## 适用场景

- 把 Python 写的 Agent 快速变成 API 供任意语言调用
- 控制 Agent 每次运行的成本、时长与步数上限
- 在自己基础设施或离线环境中部署 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8:  The fastest way to turn an AI agent into an API.
> L44: - **Any model.** 1,000+ models, tools and integrations, one API key.
> L53: - **Cloud** is the default: aixplain hosts and scales the agent for you.

## 星数曲线

```mermaid
xychart-beta
    title "aixplain/aiXplain 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-25"]
    y-axis "stars" 57 --> 60
    line [59, 58, 58]
```

2026-11-26 59 → 2026-12-25 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5203b84f7127` · [字段定义](../../DATASET.md)*
