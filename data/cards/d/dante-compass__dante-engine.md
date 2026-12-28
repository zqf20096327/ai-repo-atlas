# dante-compass/dante-engine

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dante-compass/dante-engine) · [官网](https://www.herodotus.cn) · 个人维护 · 中文 README

**面向企业微服务与 AI Agent 开发的 Java 组件库**

Dante Engine 是 Dante Cloud 微服务项目的核心组件库，从主工程单独拆出以便多项目共享代码，并已提前编译发布至中央仓库以提升主工程编译效率。整个 Dante Cloud 体系基于 Spring 生态（Spring Boot 4.2.1、Spring Cloud 2026.0.1、Spring AI 2.1.1 等），采用 DDD 设计，覆盖 IoT 设备认证、三级等保、国密数字信封加密等多层次安全机制，支持阻塞式与响应式服务并行及多租户。版本号前三段跟随 Spring Boot 版本，维护者按 master/develop/历史分支组织代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套代码支持微服务与单体两种架构切换（Dante Cloud 层面声明）
- 核心组件库已预编译发布中央仓库，供多项目共享
- 面向 AI Agent 开发的智能基座，集成 Spring AI 2.1.1
- 覆盖 IoT 设备认证、国家三级等保、国密数字信封等安全体系

## 适用场景

- 作为企业级微服务系统的底层组件库复用
- 基于 Spring AI 构建企业 AI Agent 应用
- 需要等保合规与国密加密的企业应用基座

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Dante Cloud** 国内首个支持阻塞式和响应式服务并行的、开箱即用的企业级云原生微服务基座和面向 AI Agent 开发的智能基座。是采用**领域驱动模型(DDD)**设计思想，以「**高质量代码、低安全漏洞**」为核
> L38: Dante Engine 为 Dante Cloud 微服务项目核心组件库，是 Dante Cloud 项目核心内容。单独提取一个工程，一方面便于多项目共享代码，提升代码维护的便捷性；另一方面，Dante Engine 已经提前编

## 星数曲线

```mermaid
xychart-beta
    title "dante-compass/dante-engine 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-29 22 → 2026-12-28 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `919c1157e2ab` · [字段定义](../../DATASET.md)*
