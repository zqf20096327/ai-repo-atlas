# opentron-it-com/OpenTron

⭐ 18 · Java · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/opentron-it-com/OpenTron) · [官网](https://opentron.it.com/) · 个人维护

**Java 21 多智能体编排引擎，面向企业级自主工作流**

基于 Java 21 虚拟线程、Spring Boot 与 PostgreSQL 构建的有状态多智能体编排器与安全运行时，宣称单 JVM 进程内运行 agent 工作流与任务队列，宣称支持万级并发连接。附带 CJAE 机密计算规范：可在 AWS Nitro Enclaves 与 Google Cloud Confidential Space 等 TEE 中运行，使用 Panama FFM API 做堆外内存清零，并提供 @ConfidentialAI 注解式访问控制。README 未给出安装命令，仓库声明为 source-available，未经书面许可不得使用、修改或分发。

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

- Java 21 虚拟线程单 JVM 内编排 agent 工作流与任务队列
- 支持 AWS Nitro Enclaves 与 GCP Confidential Space TEE 运行
- @ConfidentialAI 注解加 OIDC/JWT 多租户上下文校验
- 堆外 MemorySegment 内存清零与 GraalVM AOT 编译选项

## 适用场景

- 在 JVM 技术栈中构建多 agent 自主工作流
- 在 TEE 环境中运行处理敏感数据的 AI 工作流
- 企业内高并发后台 agent 任务编排

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **JVMAI** is a high-density, stateful multi-agent AI orchestrator and secure runtime built natively on **Java 21**,
> L32: By leveraging **Java 21 Virtual Threads (Project Loom)**, **Spring Boot**, and strongly typed contracts, JVMAI exec

## 星数曲线

```mermaid
xychart-beta
    title "opentron-it-com/OpenTron 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-08 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `10f911b062cf` · [字段定义](../../DATASET.md)*
