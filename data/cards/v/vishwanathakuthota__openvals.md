# vishwanathakuthota/openvals

⭐ 121 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/vishwanathakuthota/openvals) · [官网](https://openvalidations.com) · 个人维护

**给企业用的 LLM 评估与信任基准测试框架**

OpenVals 是一个 CLI 形式的 LLM 评估与基准测试框架，除准确率、延迟、语义相似度外，还输出事实性分析、幻觉概率指数（HPI）、决策可靠性评分（DRS）与数据集健康评分（DHS）。提供 benchmark、validate-dataset、version 等命令，支持并行执行与本地模型发现、agent 监控。内置金融、医疗、网络安全、法律等领域的基准数据集。通过 pip 安装，主要面向需要模型选型、私有化 AI 验证与治理就绪度评估的企业用户。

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

- 决策可靠性评分（DRS）综合 9 个维度评估生产可用性
- 幻觉概率指数（HPI）分四级输出风险等级
- 数据集校验 CLI：schema、质量、重复检测与健康评分
- 支持并行多模型基准测试与本地模型发现

## 适用场景

- 部署前对比 GPT、Claude、Llama、私有模型的信任度
- 验证跑在 Ollama/vLLM 上的企业私有 AI
- 采购前对厂商 AI 方案做基准测试
- 生成面向管理层的 AI 就绪度报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: OpenVals is an enterprise-grade AI evaluation and trust platform designed to help organizations measure, compare, va
> L23: OpenVals is an AI Trust Intelligence Platform that helps enterprises evaluate, validate, benchmark, and govern AI s
> L175: openvals benchmark \

## 星数曲线

```mermaid
xychart-beta
    title "vishwanathakuthota/openvals 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 44 --> 128
    line [51, 52, 62, 58, 121, 121]
```

2026-11-25 51 → 2026-12-24 121（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `94b14b142bb2` · [字段定义](../../DATASET.md)*
