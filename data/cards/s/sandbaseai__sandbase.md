# sandbaseai/sandbase

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sandbaseai/sandbase) · [官网](https://www.sandbase.ai) · 组织维护 · 中文 README

**给开发者提供 4500+ 模型与数据 API 的聚合目录、SDK 与 Agent 运行环境**

本仓库包含 SandBase 平台的 Python/TypeScript/Go SDK、示例与每日更新的 API 目录快照，收录 850+ AI 模型与 3700+ 数据 API（社媒、搜索/SEO、电商、金融等 350+ 平台）。所有能力通过统一 `POST /v1/run` 调用，端点与 OpenAI SDK 兼容，同时接受 Anthropic 与 Gemini 请求格式；Agent 遵循 OpenAI Agents API，自带沙箱（兼容 E2B SDK）与 discover/inspect/run 工具。沙箱、Agent 与每日 100 次数据 API 调用免费，其余按目录中的结构化价格表计费。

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

- 4,500+ 模型与数据 API 统一 `POST /v1/run` 调用，目录每日刷新并记录价格历史
- Python/TypeScript/Go 三语言无依赖 SDK，附 OpenAPI 3.1 规范与四种语言示例
- Agent 遵循 OpenAI Agents API，默认带 discover/inspect/run 工具并在兼容 E2B SDK 的沙箱中运行
- 沙箱、Agent 与每日 100 次数据 API 调用免费，价格表按参数预计算

## 适用场景

- 为个人 Agent 一键接入 4500+ 模型与数据 API
- 在自己的应用中用同一个 key 直接调用模型、搜索或社媒数据接口
- 用 new-api/one-api/LiteLLM 做网关中转时读取导出的价格文件
- 离线浏览与检索目录快照、比较不同定价档位的请求成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L32: This repository contains SDKs, examples and the daily catalog snapshot. Use the CLI repository to install and conne
> L61: Create an agent, give it a job, get the answer. Every agent can find and call any of the 4,500+ models and APIs on 
> L233: **Is SandBase OpenAI-compatible?** Yes. Chat Completions, Responses and the Agents API work with the official Open

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/sandbase 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 52
    line [6, 7, 13, 20, 28, 39, 48]
```

2026-11-24 6 → 2027-01-01 48（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `374f7d9546e7` · [字段定义](../../DATASET.md)*
