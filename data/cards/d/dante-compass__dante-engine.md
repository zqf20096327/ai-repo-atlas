# dante-compass/dante-engine

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dante-compass/dante-engine) · [官网](https://www.herodotus.cn) · 个人维护 · 中文 README

**给企业开发者提供微服务与 AI Agent 基座的核心组件库**

Dante Engine 是 Dante Cloud 微服务项目的核心组件库工程，从主工程拆分出来以便多项目共享代码；已提前编译并发布至中央仓库，用于提升主工程编译效率。项目整体为基于 Spring 生态（Spring Boot/Spring Cloud/Spring AI）的企业级云原生微服务基座，采用 DDD 设计，支持阻塞式与响应式服务并行，覆盖 IoT 设备认证、等保三级、国密数字信封加密与多租户，并支持一套代码在微服务与单体架构间切换。README 未提供安装命令，通过 Maven 中央仓库引用。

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

- 核心组件库单独发布至中央仓库，供 Dante Cloud 主工程及其他项目复用
- 支持阻塞式与响应式服务并行的微服务基座
- 覆盖 IoT 设备认证、国家三级等保、国密数字信封加密等安全体系
- 宣称一套代码可在微服务与单体两种架构间切换

## 适用场景

- 构建企业级 Spring Cloud 微服务应用底座
- 搭建面向 AI Agent 的智能应用基座
- 需要多租户与等保合规的微服务系统
- IoT 设备接入认证场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Dante Cloud** 国内首个支持阻塞式和响应式服务并行的、开箱即用的企业级云原生微服务基座和面向 AI Agent 开发的智能基座。是采用**领域驱动模型(DDD)**设计思想，以「**高质量代码、低安全漏洞**」为核
> L38: Dante Engine 为 Dante Cloud 微服务项目核心组件库，是 Dante Cloud 项目核心内容。单独提取一个工程，一方面便于多项目共享代码，提升代码维护的便捷性；另一方面，Dante Engine 已经提前编

## 星数曲线

```mermaid
xychart-beta
    title "dante-compass/dante-engine 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `90d47c4dc57d` · [字段定义](../../DATASET.md)*
