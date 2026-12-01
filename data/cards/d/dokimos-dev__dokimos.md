# dokimos-dev/dokimos

⭐ 64 · Java · MIT · 推送 2026-11-12 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**Java/Kotlin 开发者的 LLM 与 Agent 评测框架，跑在 JUnit 和 CI**

面向 Java 与 Kotlin 应用开发者的 LLM 评测框架：内置幻觉检测、忠实度、上下文相关性、LLM as a judge 等评测器，支持从 JSON/CSV 加载数据集并以参数化测试方式在 JUnit 中运行评测；可评测 Agent 的工具调用、任务完成与执行轨迹，跟踪 token、成本与延迟，实验结果可导出 JSON/HTML/Markdown/CSV，质量下降时使 CI 构建失败。提供可选的实验跟踪服务器（Docker 部署，含 Web UI）与 MCP server 模块。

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

- JUnit 参数化测试集成与 CI/CD 就绪（质量下降可 fail build）
- 内置幻觉检测、忠实度、上下文相关性与 LLM as a judge 评测器
- Agent 评测：工具调用校验、任务完成、参数幻觉检测
- 可选实验服务器提供 Web UI 跟踪与对比历史结果

## 适用场景

- 为 Java/Kotlin 的 LLM 应用建立回归测试并接入 CI 流水线
- 评测 RAG 流水线和 AI 助手的回答质量
- 验证 Agent 工具调用的正确性与可靠性
- 长期跟踪实验指标并导出报表

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L26: - **Agent evaluation**: Evaluate AI agents with tool call validation, task completion, argument hallucination detec

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-12-01"]
    y-axis "stars" 59 --> 65
    line [60, 61, 60, 61, 62, 63, 64, 64]
```

2026-10-29 60 → 2026-12-01 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `22cc87cd94ca` · [字段定义](../../DATASET.md)*
