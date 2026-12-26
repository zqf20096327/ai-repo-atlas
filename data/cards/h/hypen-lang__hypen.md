# hypen-lang/hypen

⭐ 63 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hypen-lang/hypen) · [官网](https://hypen.space) · 组织维护

**声明式 UI 语言与引擎：一次编写，流式渲染到多端**

开源的跨平台声明式 UI 语言与引擎，通过 UI streaming 将同一界面以原生补丁形式推送到 Web（DOM/Canvas）、Android、iOS（预览）与桌面端。后端可用 Rust、TypeScript、Go、Kotlin、Swift 编写，配套各语言 Server SDK；工程基于 Rust 解析器与 WASM 引擎，提供响应式状态、路由、热重载、Hypen Studio 预览等特性。CLI 运行依赖 Bun 1.2+；iOS 渲染为预览状态，1.0 后 SDK 将拆分至独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DSL→AST→IR→补丁 流水线，同一补丁格式驱动 DOM/Canvas/Compose/SwiftUI/桌面渲染器
- 提供 TS、Go、Rust、Swift、Kotlin 五种服务端 SDK
- 内置热重载、Hypen Studio 实时预览、LSP 与 Tailwind 类名解析
- 声明式语法面向开发者与 LLM 双方设计

## 适用场景

- 用一套代码同时维护 Web、iOS、Android 与桌面应用
- 由 Rust/Go/Kotlin 等后端直接驱动原生界面
- 构建由 LLM 生成或操作的声明式 UI 应用

## 场景标签

 · 领域:软件开发/跨平台 UI 框架

## 证据(README 行号)

> L12:  An open-source cross-platform language and engine for building universal software that runs natively on all platfo
> L21: - **Developer and LLM friendly** — Hypen was designed to be easy to learn and use for both humans and machines, all
> L247: - **iOS/macOS** (`hypen-renderer-swift`) — SwiftUI native renderer (preview; Swift package `HypenSwift` from hypen

## 星数曲线

```mermaid
xychart-beta
    title "hypen-lang/hypen 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 63]
```

2026-11-27 60 → 2026-12-26 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a32b99b3b0fe` · [字段定义](../../DATASET.md)*
