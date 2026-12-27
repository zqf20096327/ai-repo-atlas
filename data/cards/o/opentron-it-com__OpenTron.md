# opentron-it-com/OpenTron

⭐ 19 · Java · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/opentron-it-com/OpenTron) · [官网](https://opentron.it.com/) · 个人维护

**面向企业的 Java 多智能体编排引擎与机密计算运行时**

基于 Java 21 虚拟线程、Spring Boot 与 PostgreSQL 构建的有状态多智能体编排器，声称支持单 JVM 内万级并发任务，并提供机密 AI 引擎（CJAE）规范：可在 Google Cloud Confidential Space 与 AWS Nitro Enclaves 等 TEE 环境中运行，使用 Project Panama FFM API 做堆外内存清零，通过 @ConfidentialAI 注解声明式保护方法与工作流。仓库为 source-available，仅可查看评估，未授予使用、修改或商用权利，且 README 未提供安装运行步骤。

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

- Java 21 虚拟线程实现单 JVM 内智能体编排与任务队列
- CJAE 规范：TEE 隔离（AWS Nitro Enclaves / GCP Confidential Space）
- Panama FFM 堆外 MemorySegment 与任务完成后内存清零
- @ConfidentialAI 注解加 OIDC/JWT 多租户上下文校验

## 适用场景

- 在 JVM 技术栈中构建多智能体自主工作流
- 企业敏感数据场景下在 TEE 中运行 AI 工作负载
- 以注解方式为 Spring Boot 方法添加机密计算保护

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: **JVMAI** is a high-density, stateful multi-agent AI orchestrator and secure runtime built natively on **Java 21**,
> L42: For enterprise workloads demanding zero-trust security, JVMAI integrates the **Confidential Java AI Engine (CJAE)**

## 星数曲线

```mermaid
xychart-beta
    title "opentron-it-com/OpenTron 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-04 18 → 2026-12-27 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b1d7fb828bfa` · [字段定义](../../DATASET.md)*
