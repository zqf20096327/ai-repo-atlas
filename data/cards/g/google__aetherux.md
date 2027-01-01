# google/aetherux

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google/aetherux) · [官网](https://aetherux.dev/) · 组织维护

**验证与修复 AI 生成 UI 并嵌入原生沙盒的 Rust 工具**

提供 Rust 编写的编译与验证层：将模型以 Jetpack Compose、SwiftUI、JSX、Flutter 或 A2UI 编写的声明式 UI 编译为数据型 IR，在无 Xcode/Gradle/模拟器/浏览器环境下渲染验证。以 MCP 服务器（@aetherux/mcp）形式向 agent 暴露六个工具：布局测量、WCAG 对比度审查、语法语义校验、零模型 token 的机械修复与像素微调、渲染与脚本交互模拟。另有 AetherHost 运行时把 LLM 生成的 UI 以能力沙盒嵌入 Android/iOS/Web/Flutter/React Native 应用。仅处理声明式 UI 子集，不编译任意业务代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个 MCP 工具：inspect/validate/fix/fit/render/sim
- aether_fix 与 aether_fit 零模型 token 完成机械修复与像素微调
- 编译为数据型 IR，经原生平台控件渲染，无 WebView/eval
- 渲染与验证可在 IDE、脚本或 CI 中运行

## 适用场景

- 让编码 agent 生成 UI 后自动校验语法、可移植性与无障碍规则
- 按设计稿 PNG 对 AI 生成的界面做像素级微调
- 将 LLM 实时生成的界面嵌入现有应用的沙盒中
- 在 CI 中对 UI 屏幕做渲染对比与响应式检查

## 场景标签

 · 领域:开发工具/AI 生成 UI 验证

## 证据(README 行号)

> L23: `@aetherux/mcp` works on Jetpack Compose, SwiftUI, React, and Flutter files
> L38: existing app code or third-party UI libraries. Your agent gets six core
> L111: * **A replacement for Compose, SwiftUI, or Flutter.** Aether renders with

## 星数曲线

```mermaid
xychart-beta
    title "google/aetherux 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 32
    line [12, 14, 15, 17, 18, 24, 29, 31]
```

2026-12-21 12 → 2027-01-01 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6248570ba33c` · [字段定义](../../DATASET.md)*
