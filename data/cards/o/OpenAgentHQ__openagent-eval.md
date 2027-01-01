# OpenAgentHQ/openagent-eval

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenAgentHQ/openagent-eval) · [官网](https://openagenthq.github.io/openagent-eval/) · 组织维护

**本地优先的 RAG 与 AI Agent 评测框架：CLI+SDK**

面向 RAG 系统与 AI Agent 的本地评测框架，以 CLI（oaeval）与 Python SDK 两种方式使用。提供 22 个内置指标覆盖检索、生成、安全、Agent 工具调用、性能与成本，支持框架无关接入 LangChain/LlamaIndex 或自定义流水线。本地运行无需云服务或登录，内置 mock provider 可离线完成完整评测流程；扩展点包括自定义指标、provider 与报告生成器。内置语料健康审计、失败归因诊断与合成测试数据生成，支持 CI 阈值检查。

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

- 22 个内置指标：检索、生成、安全、Agent 工具调用、性能与成本
- 内置 mock provider，无需 API key 即可离线跑通评测流程
- 组件归因诊断：区分检索、生成与分块的责任
- oaeval test 支持 CI 阈值检查（如 faithfulness>=0.8）

## 适用场景

- 在 CI 中为 RAG 系统设置指标阈值做回归检查
- 评估前审计知识库语料的矛盾、过时与重复内容
- 对比两次实验的评测结果定位指标变化
- 从知识库自动生成合成测试用例

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The open-source evaluation framework for RAG systems and AI Agents.**
> L25: - **Local-first** — No cloud services, dashboards, or authentication required
> L179: |**CLI + SDK**|Use via command line or import as a Python library|

## 星数曲线

```mermaid
xychart-beta
    title "OpenAgentHQ/openagent-eval 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 20
    line [16, 17, 16, 18, 19, 19]
```

2026-12-03 16 → 2027-01-01 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `67f3aab93ddc` · [字段定义](../../DATASET.md)*
