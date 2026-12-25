# NJUAgent/ChinaTravel

⭐ 142 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NJUAgent/ChinaTravel) · [官网](https://sh-jj.github.io/ChinaTravel/index.html) · 组织维护 · 中文 README

**面向语言模型的中文旅行规划基准测试集**

面向语言 agent 的真实世界旅行规划基准：提供结构化沙盒数据、自然语言查询、可执行 DSL 约束、常识校验与偏好打分。核心组件包括双语（中/英）查询与沙盒数据集、约束评估器、多种 agent 基线（LLMNeSy、LLM-modulo 等），并通过 Python/CLI/HTTP/MCP 接口暴露结构化工具。曾作为 IJCAI 2025/2026 与 AIC 2025 旅行规划挑战赛的官方基准。需 Python 3.12+，数据集从 Hugging Face/ModelScope 下载，分数须注明代码与沙盒版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语查询与沙盒数据集在 Hugging Face 和 ModelScope 发布
- 可执行 DSL 约束校验、常识验证与偏好打分的评估器
- agent_env 提供 Python/CLI/HTTP/MCP/工具调用多接口
- 内置 OpenAI 兼容运行时，支持 Chat Completions 与 Responses API

## 适用场景

- 为旅行规划类语言 agent 评测约束满足能力
- 参与旅行规划挑战赛的提交前自评
- 生成带可审计约束的合成查询数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: ChinaTravel is a real-world travel-planning benchmark for language agents. It
> L1: [ICLR'26] ChinaTravel: An Open-Ended Travel Planning Benchmark with Compositional Constraint Validation for Language

## 星数曲线

```mermaid
xychart-beta
    title "NJUAgent/ChinaTravel 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 141 --> 143
    line [142, 142]
```

2026-12-14 142 → 2026-12-25 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `752d74fb8e72` · [字段定义](../../DATASET.md)*
