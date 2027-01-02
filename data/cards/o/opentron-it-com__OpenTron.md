# opentron-it-com/OpenTron

⭐ 19 · Java · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/opentron-it-com/OpenTron) · [官网](https://opentron.it.com/) · 个人维护

**Java 21 多 Agent 编排器：单 JVM 高并发运行自主工作流**

基于 Java 21 虚拟线程、Spring Boot 与 PostgreSQL 的有状态多 Agent AI 编排器与安全运行时，宣称在单个 JVM 进程内支撑 10,000+ 并发任务，无需外置 Redis/Celery 等消息基础设施。附带 CJAE 机密计算规范：支持在 AWS Nitro Enclaves 与 Google Cloud Confidential Space 等 TEE 中运行，通过 Project Panama FFM 实现堆外内存清零、@ConfidentialAI 声明式防护与 OIDC/JWT 多租户校验。README 未提供安装步骤，仓库声明为 source-available，仅可查看评估，使用/修改/分发需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Java 21 虚拟线程实现单进程内多 Agent 工作流编排与内置任务队列
- 支持 AWS Nitro Enclaves / GCP Confidential Space 的 TEE 隔离运行
- @ConfidentialAI 注解式防护与堆外 MemorySegment 内存清零
- 声称单 JVM 内 ~2,750 tasks/sec 吞吐与 100% 任务完成率基准

## 适用场景

- 在单 JVM 中高并发运行多 Agent 自主工作流
- 企业敏感数据场景下在 TEE 中隔离运行 AI 推理与 RAG
- 以强类型 Java 契约替代 Python 动态栈构建 Agent 系统

## 场景标签

`多智能体` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: **JVMAI** is a high-density, stateful multi-agent AI orchestrator and secure runtime built natively on **Java 21**,
> L31: While mainstream AI frameworks rely on heavy, resource-leaking Python runtimes (LangChain, CrewAI, AutoGen) that qu
> L111: This repository is source-available. The code is publicly visible for evaluation and review purposes only. No righ

## 星数曲线

```mermaid
xychart-beta
    title "opentron-it-com/OpenTron 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-04 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c6358b05043c` · [字段定义](../../DATASET.md)*
