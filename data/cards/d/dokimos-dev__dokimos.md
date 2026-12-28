# dokimos-dev/dokimos

⭐ 66 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**给 Java/Kotlin 开发者的 LLM 与 Agent 评测框架，跑在 JUnit 和 CI 中**

面向 Java 与 Kotlin LLM 应用的评测框架：提供幻觉检测、忠实度、上下文相关性、LLM as a judge 等内置评估器，支持从 JSON/CSV 加载数据集，在 JUnit 参数化测试与 CI/CD 流水线中运行，并可评估 agent 的工具调用、任务完成与执行轨迹。提供质量回归门禁、成本与延迟跟踪、实验结果导出（JSON/HTML/Markdown/CSV）。通过 Maven/Gradle 引入，模块化集成 Spring AI、LangChain4j、Koog、Embabel、Google ADK 等；另有可选实验服务器，用 docker-compose 部署并提供 Web UI。要求 Java 17+，部分集成需 Java 21。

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

- 内置幻觉检测、忠实度、上下文相关性与 LLM as a judge 评估器
- 以 @DatasetSource 作为 JUnit 参数化测试运行，支持质量回归门禁
- agent 评估：工具调用校验、参数幻觉检测与执行轨迹评分
- 实验结果导出为 JSON/HTML/Markdown/CSV，可上报可选 Web UI 服务器

## 适用场景

- 在 CI/CD 流水线中对 LLM 应用做回归测试并在质量下降时使构建失败
- 评估用 LangChain4j 或 Spring AI 构建的 RAG 流水线与 AI 助手
- 对使用工具的 agent 进行工具调用正确性与任务完成度评分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L24: - **Framework agnostic**: Works with LangChain4j, Spring AI, Spring AI Alibaba, Google ADK (Java & Kotlin), Koog, a

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-11-29 64 → 2026-12-28 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `abc0cf32856e` · [字段定义](../../DATASET.md)*
