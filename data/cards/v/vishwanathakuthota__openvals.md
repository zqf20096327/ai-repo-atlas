# vishwanathakuthota/openvals

⭐ 121 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/vishwanathakuthota/openvals) · [官网](https://openvalidations.com) · 个人维护

**LLM 评测与基准测试工具：开发者用同一数据集对比模型**

OpenVals 是一个面向开发者、FDE、ML 工程师与研究人员的 Python 评测与信任平台。功能覆盖模型基准测试（同一数据集跑多模型，输出准确性、延迟与 DRS 报告）、本地 AI 资产发现（硬件、Ollama 模型、MCP 服务、RAG 管道扫描）、agent 运行监控，以及数据集校验与 RAG 评测，支持本地 HTML/CSV/JSON 报告。基准运行中途失败的模型会被排除出评分。Community Edition 许可，商业使用需另行协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单命令行工具完成 AI 资产发现、agent 监控与模型基准测试
- 内置 finance/healthcare/legal/software 领域基准数据集
- 扫描本地项目中的硬件、Ollama 模型、MCP 服务与 RAG 管道
- 评测报告含准确性、延迟与 Decision Reliability Score

## 适用场景

- 用同一数据集对比多个模型，为部署选型出报告
- 盘点本地机器上运行的模型、MCP 服务与 RAG 配置
- 监控已接入 agent 的运行活动状态
- 无需模型或 API key 体验数据集校验流程

## 场景标签

`模型评测` `RAG` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: Unlike traditional AI benchmarks that focus only on accuracy, OpenVals evaluates performance, trustworthiness, factu
> L11: OpenVals is a Python toolkit for developers, FDE, ML engineers and researchers who need to compare language models 

## 星数曲线

```mermaid
xychart-beta
    title "vishwanathakuthota/openvals 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-22", "2027-01-02"]
    y-axis "stars" 52 --> 127
    line [62, 58, 121, 121]
```

2026-12-03 62 → 2027-01-02 121（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a02b7fa90d78` · [字段定义](../../DATASET.md)*
