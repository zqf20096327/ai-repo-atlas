# dokimos-dev/dokimos

⭐ 66 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**Java/Kotlin 的 LLM 应用评测框架，跑在 JUnit 与 CI 中**

面向 Java/Kotlin 的 LLM 应用评测框架：内置幻觉检测、忠实度、上下文相关性、LLM as a judge 等评估器；测试用例可从 JSON/CSV 加载或编程定义，并以 JUnit 参数化测试形式运行，可通过提交基线在质量下降时使构建失败（回归门）。支持对 agent 的工具调用正确性、任务完成度、参数幻觉与工具可靠性进行检查，并逐调用记录 token、成本与延迟。多模块发布于 Maven Central，另提供可选的实验跟踪服务器（Web UI，docker-compose 部署）与 MCP server。Embabel 集成要求 Java 21+。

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

- JUnit 集成，评测以参数化测试跑在现有测试套件与 CI 中
- 内置幻觉检测、忠实度、上下文相关性、LLM as a judge 评估器
- agent 评测：工具调用校验、任务完成、参数幻觉检测
- 回归门：基线对比，质量下降时构建失败；实验结果导出 JSON/HTML/Markdown/CSV

## 适用场景

- 在 CI/CD 中为 LLM 应用设置质量回归门禁
- 对基于 Spring AI / LangChain4j 的 RAG 与 agent 做批量数据集评测
- 跨运行聚合实验结果并跟踪质量随时间的变化
- 多轮对话模拟生成测试数据集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L26: - **Agent evaluation**: Evaluate AI agents with tool call validation, task completion, argument hallucination detec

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2b9c2bbc8d4a` · [字段定义](../../DATASET.md)*
