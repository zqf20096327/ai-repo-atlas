# ozkary/ai-engineering

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/ozkary/ai-engineering) · [官网](https://www.ozkary.com) · 个人维护

**面向开发者的企业级 AI agent 工程参考架构与教程目录**

该仓库以工程蓝图与实操目录形式组织，核心是 /adk 目录下的 Google ADK 多代理课程与参考架构：通过 BaseAgent 渐进继承构建 8 个阶段的代理（身份、工具循环、记忆、安全加固、技能、编排），集成 MCP 数据仓库工具（BigQuery/GCS/Snowflake）、HMAC-SHA256 提示签名防护、DDD 技能与 Gherkin 规格验证。另含 LangChain/LangGraph 制造业代理、代码生成、Smart Charts 等跨框架用例。每个模块配套博客文章与视频；运行时用 uv 管理，Python 3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 阶段渐进继承的 Google ADK 代理目录（BaseAgent → WorkflowAgent）
- HMAC-SHA256 签名提示与 GCP Secret Manager 的供应链提示注入防护
- MCP 工具集解耦 BigQuery、GCS、Snowflake 数据平台
- 含 Sequential/Parallel/Loop/动态路由的多代理编排套件

## 适用场景

- 按课程逐步学习构建生产级多代理系统
- 为企业 agent 引入提示签名与安全护栏
- 将 BigQuery/Snowflake 数据仓库通过 MCP 接入 agent 工具循环

## 场景标签

`Agent 框架` `多智能体` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L17: This repository serves as a comprehensive engineering blueprint and hands-on catalog for building production-grade 
> L19: - **Google ADK Multi-Agent Systems (`/adk`):** A complete, step-by-step curriculum and reference architecture demon
> L24: ## 🤖 Google ADK (Agent Development Kit) Solutions Catalog

## 星数曲线

```mermaid
xychart-beta
    title "ozkary/ai-engineering 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7c990ad40ab7` · [字段定义](../../DATASET.md)*
