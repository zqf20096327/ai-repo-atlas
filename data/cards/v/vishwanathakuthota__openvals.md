# vishwanathakuthota/openvals

⭐ 62 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/vishwanathakuthota/openvals) · [官网](https://openvalidations.com) · 个人维护

**面向企业的 LLM 评测与信任基准框架**

OpenVals 是一个以 Python 包（pip install openvals）安装、CLI 驱动的 LLM 评测与基准框架，面向需要在生产部署前验证 AI 系统的企业。除准确率与延迟外，提供多维评测引擎（可靠性、一致性、安全、事实性）、Decision Reliability Score（DRS）部署信任指标、Factuality Engine、Hallucination Probability Index（HPI），以及含 schema/重复/缺失字段校验与 Dataset Health Score 的数据集验证 CLI，支持并行执行与多模型对比报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多维评测引擎与部署导向的 Decision Reliability Score（DRS）
- Hallucination Probability Index（HPI）幻觉概率分级输出
- 数据集验证 CLI：schema/质量/重复/缺失校验与 DHS 评分
- 支持并行模型执行与标准化排名报告

## 适用场景

- 部署前对比多个 LLM 在金融/医疗/法律等领域的表现
- 采购决策前对厂商 AI 方案做基准测试
- 评估企业私有化部署模型（如 Ollama/vLLM）的可靠性
- 上线前检测模型幻觉风险与事实性问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: OpenVals is an enterprise-grade AI evaluation and trust platform designed to help organizations measure, compare, va
> L169: pip install openvals
> L260: Supported:

## 星数曲线

```mermaid
xychart-beta
    title "vishwanathakuthota/openvals 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 40 --> 64
    line [47, 48, 42, 50, 52, 51, 52, 62, 62]
```

2026-10-29 47 → 2026-12-01 62（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `caf008c9f195` · [字段定义](../../DATASET.md)*
