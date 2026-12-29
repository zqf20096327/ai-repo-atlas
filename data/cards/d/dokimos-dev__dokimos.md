# dokimos-dev/dokimos

⭐ 66 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**给 Java/Kotlin 开发者的 LLM 与 Agent 评测框架**

面向 Java 与 Kotlin 的 LLM 应用评测框架：提供幻觉检测、忠实度、上下文相关性、LLM-as-a-judge 等内置评估器，支持从 JSON/CSV 加载数据集并批量运行实验、导出 JSON/HTML/Markdown/CSV 报告。通过 JUnit 参数化测试与基线回归门禁接入现有测试套件与 CI/CD；提供 tool call 校验、任务完成度、参数幻觉检测等 Agent 评测能力，以及可选的实验追踪服务器（Docker 部署，带 Web UI）。要求 Java 17+，Embabel 集成需 Java 21。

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

- JUnit 集成：评测以参数化测试形式在现有测试套件中运行
- 内置幻觉检测、忠实度、上下文相关性、LLM-as-a-judge 评估器
- Agent 评测：tool call 校验、任务完成度、参数幻觉检测
- 回归门禁与基线提交，质量下降时使构建失败，并对可疑样本重跑以降低噪声

## 适用场景

- 在 CI/CD 中对 LLM 应用做回归测试，质量下降时阻断构建
- 评测使用工具调用的 AI Agent 行为与执行轨迹
- 批量运行数据集实验并聚合通过率、成本与延迟指标
- 用可选 Server 在 Web UI 中长期跟踪实验结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L26: - **Agent evaluation**: Evaluate AI agents with tool call validation, task completion, argument hallucination detec

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-11-30 64 → 2026-12-29 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d7eacfa169ca` · [字段定义](../../DATASET.md)*
