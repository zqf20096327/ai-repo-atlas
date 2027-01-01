# Fuusio/kide

⭐ 11 · Kotlin · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Fuusio/kide) · [官网](https://fuusio.org) · 个人维护

**面向 Kotlin Multiplatform 的严格 MVI 架构库，内置 MCP 服务器供 AI 代理调试**

Kotlin Multiplatform 架构库，提供严格 MVI 表现层（ViewIntent→Action→ViewState/SideEffect）与可选 Clean Architecture 分层，目标平台为 Android、iOS 与 JVM 桌面，集成 Compose Multiplatform、Navigation 3、Koin、Decompose 与 Voyager。核心机制包括无损 intent 队列、确定性同步归约、副作用恰好一次送达与错误隔离。差异化在于 kide-devtools 模块内嵌 MCP 服务器与 FlightRecorder，使 AI 编码代理可连接运行中的应用、派发 intent、读取状态轨迹并生成回归测试脚手架。发布于 Maven Central，最新版本 2.5.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 MCP 服务器，AI 代理可连接运行中的应用派发 intent、读取状态轨迹并生成 Kotest 回归测试
- 无损 intent 队列、确定性同步归约、副作用缓冲且恰好一次送达、错误不中断 intent 循环
- 纯 Kotlin 编写的多平台核心，跨 Android/iOS/Desktop 共享逻辑
- 高度模块化（kide/kide-navigation/kide-koin/kide-devtools 等），按需引入

## 适用场景

- 为 Android/iOS/桌面应用搭建可测试的 MVI 表现层架构
- 让 AI 编码代理连接运行中的应用进行调试并生成回归测试
- 需要跨进程死亡的类型安全导航与状态持久化的多平台应用
- 与 Clean Architecture 分层结合管理大型应用的领域逻辑

## 场景标签

 · 领域:移动/桌面应用开发框架

## 证据(README 行号)

> L8: **The First AI-Agent Native MVI Architecture for Kotlin Multiplatform (KMP).**
> L21: * **Built for AI Agents:** Kide is the first architecture that ships with an embedded Model Context Protocol (MCP) 
> L33: Using the `kide-devtools` module, Kide keeps a queryable, causally ordered trace of every processor's life. An embe

## 星数曲线

```mermaid
xychart-beta
    title "Fuusio/kide 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-26 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `105a09a0a9a2` · [字段定义](../../DATASET.md)*
