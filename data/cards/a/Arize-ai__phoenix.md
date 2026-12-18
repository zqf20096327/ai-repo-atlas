# Arize-ai/phoenix

⭐ 12,722 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护

**为 AI agent 开发者提供追踪、评估与改进的观测平台**

开源的 AI agent 追踪与评估平台：记录 agent 每次运行的模型调用、检索、工具调用等步骤形成 trace，用 LLM/代码/内置评估器对线上流量打分，结合人工标注与用户反馈；将失败 trace 存为数据集并运行实验对比改动效果。提供 playground 侧边对比 prompt 版本、评估测试接入 CI、内置 PXI agent 与 MCP server。基于 OpenTelemetry 构建，框架与厂商无关，支持 Python/TypeScript/Java/Go 接入，通过 pip/Docker/Kubernetes 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录模型调用、检索与工具调用的 trace，按会话分组并统计成本
- 项目评估器对线上 span/trace/session 实时打分，结果存为标注
- 数据集与实验机制对比改动对各评分指标的影响
- 内置 PXI agent、MCP server 与 px CLI 供人类与编码 agent 查询数据

## 适用场景

- 排查生产环境 agent 运行失败的具体步骤与 token/耗时分布
- 用失败 trace 构建数据集，在发布前实验验证改动是否有效
- 在 CI 中以评估测试拦截指标下降的变更
- 侧边对比多个 prompt 版本的正确性与忠实度评分

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L51:  Phoenix is an open-source platform to trace, evaluate, and improve AI agents.
> L169: Phoenix is built on OpenTelemetry and is vendor, language, and framework agnostic. Add the OpenInference instrumen
> L171:  How your agents connect to Phoenix. Coding agents, custom agents, and app builders send data over OpenTelemetry a

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 12312 --> 12735
    line [12347, 12357, 12366, 12369, 12375, 12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684, 12700]
```

2026-11-19 12,347 → 2026-12-18 12,700（+353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b782e560d1f8` · [字段定义](../../DATASET.md)*
