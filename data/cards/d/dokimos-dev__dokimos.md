# dokimos-dev/dokimos

⭐ 64 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dokimos-dev/dokimos) · [官网](https://dokimos.dev) · 组织维护

**Java/Kotlin 开发者的 LLM 应用评估框架，可跑在 JUnit 与 CI 中**

面向 Java 与 Kotlin 的 LLM 应用评估框架：提供幻觉检测、忠实度、上下文相关性、LLM-as-a-judge 等内置评估器，并支持对 agent 的工具调用校验、任务完成度与参数幻觉检查。以参数化测试形式接入 JUnit，可嵌入既有测试套件与 CI/CD 流水线，数据集支持 JSON/CSV/编程定义，实验结果可聚合并导出 JSON/HTML/Markdown/CSV。要求 Java 17+，Embabel 集成要求 Java 21。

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

- 内置评估器：幻觉检测、忠实度、上下文相关性、LLM as a judge
- agent 评估：工具调用校验、任务完成度、参数幻觉检测
- 从 JSON/CSV/代码加载数据集，随代码做版本管理
- 可选实验服务器（docker compose 部署）提供 Web UI 跟踪历史结果

## 适用场景

- 在 CI 中把 LLM 回答质量检查作为测试运行，质量下降时使构建失败
- 对使用工具调用的 AI agent 评估其工具使用行为
- 跨数据集批量运行实验并聚合通过率指标
- 跟踪多次运行的成本、token 与延迟数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Dokimos is an evaluation framework for LLM applications in Java and Kotlin. It helps you evaluate responses, track 
> L19: It integrates with **JUnit**, **LangChain4j**, **Spring AI**, **Spring AI Alibaba**, **Google ADK (Java & Kotlin)**
> L26: - **Agent evaluation**: Evaluate AI agents with tool call validation, task completion, argument hallucination detec

## 星数曲线

```mermaid
xychart-beta
    title "dokimos-dev/dokimos 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-24 64 → 2026-12-23 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1ae970abc0ed` · [字段定义](../../DATASET.md)*
