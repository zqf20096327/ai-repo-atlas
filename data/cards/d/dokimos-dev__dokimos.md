# dokimos-dev/dokimos

⭐ 65 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**给 Java/Kotlin 开发者的 LLM 与 agent 评测框架，跑在 JUnit 和 CI 里**

面向 Java 与 Kotlin 的 LLM 应用评测框架：内置幻觉检测、faithfulness、上下文相关性、LLM-as-a-judge 等评估器，支持从 JSON/CSV 或代码定义数据集，批量实验并聚合指标导出为 JSON/HTML/Markdown/CSV。通过 JUnit 参数化测试接入现有测试套件与 CI/CD，提供回归门禁（基线提交后质量下降即失败构建）与多轮对话模拟。可评估 agent 的工具调用、任务完成与参数幻觉，并提供可选的实验跟踪服务器（web UI）。要求 Java 17+，MIT 许可。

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

- 内置幻觉检测、faithfulness、上下文相关性、LLM-as-a-judge 等评估器
- JUnit 参数化测试集成与回归门禁（基线失败即阻断构建）
- agent 评测：工具调用校验、任务完成、参数幻觉检测
- 按模块集成 LangChain4j、Spring AI、Google ADK、Koog、Embabel

## 适用场景

- 把 LLM 回答质量测试纳入现有 JUnit 测试套件和 CI 流水线
- 评估使用工具调用的 AI agent 行为与可靠性
- 跟踪多次运行的实验指标并在质量回退时阻断合并
- 为评测团队搭建带 web UI 的实验跟踪服务

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L23: - **JUnit integration**: Run evaluations as parameterized tests in your existing test suite.

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 63 --> 66
    line [64, 65]
```

2026-11-26 64 → 2026-12-25 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `25352193840f` · [字段定义](../../DATASET.md)*
