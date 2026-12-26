# dokimos-dev/dokimos

⭐ 65 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**面向 Java/Kotlin 开发者的 LLM 应用与 Agent 评测框架**

运行于 JUnit 与 CI/CD 流水线中的评测框架：内置幻觉检测、faithfulness、上下文相关性、LLM-as-a-judge 等评测器，支持从 JSON/CSV 加载数据集做批量实验并导出 JSON/HTML/Markdown/CSV 报告；对 Agent 可校验工具调用、任务完成与参数幻觉，并提供提交基线后质量下降即失败构建的回归门。通过独立模块接入 LangChain4j、Spring AI、Spring AI Alibaba、Google ADK、Koog、Embabel 等，Kotlin 提供 DSL。需 Java 17+，Embabel 集成需 Java 21。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置幻觉检测、faithfulness、上下文相关性、LLM-as-a-judge 评测器
- Agent 评测：工具调用校验、任务完成、参数幻觉检测、工具可靠性
- 回归门：提交基线后质量下降即令构建失败，可疑样本重跑降低噪声
- 提供可选 Experiment Server（API + Web UI）与 MCP server

## 适用场景

- 在现有 JUnit 测试套件与 CI 中对 LLM 回答做参数化评测
- 为 RAG 系统与 AI Agent 建立质量基线并在回归时阻断构建
- 跨数据集批量跑实验并按 token 成本与延迟归因各适配器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  The LLM evaluation framework for Java and Kotlin
> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-27 64 → 2026-12-26 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e27221381b31` · [字段定义](../../DATASET.md)*
