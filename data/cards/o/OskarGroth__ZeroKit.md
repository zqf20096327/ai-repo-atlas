# OskarGroth/ZeroKit

⭐ 295 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**面向 agent 时代开发者的直连 Metal 原生 UI 工具包**

一套 Swift + Metal 编写的 macOS/iOS UI 底层套件：在单个 NSView/UIView 内直接渲染原生界面，无保留视图树，空闲时 0 Hz。核心按 SwiftPM 依赖共享（ZeroKitCore/Mac/IOS/TestKit/CLI），视觉层采用 shadcn 式复制归属的蓝图配方（15 个蓝图）。为 coding agent 配套离线 CLI、MCP 检查器（--agent-inspect）、89+ 自动化 GPU/AX/IME 测试与黄金 PNG diff，使 agent 能自建自检 GPU UI。明确声明并非 SwiftUI/AppKit/UIKit 的替代框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 NSView/UIView 直连 Metal 渲染，零保留视图树、空闲 0 Hz
- 89+ 自动化 GPU/AX/IME/compute 测试与 headless 黄金 PNG diff 验证
- shadcn 式复制归属蓝图（15 个）+ SwiftPM 共享核心
- 面向 agent 的 CLI、MCP inspector 与 skills 目录集成

## 适用场景

- 让 coding agent 生成并自检自定义 Metal UI 界面
- 为 macOS/iOS 应用构建 120 Hz 自定义画布与 Liquid Glass 效果
- 搭建菜单栏工具、命令面板、无限画布等原生界面

## 场景标签

 · 领域:开发者工具/原生 UI

## 证据(README 行号)

> L16: While building Superspace, I started straight with a custom Metal renderer instead of fighting retained view hierar
> L24: 3. **Custom GPU UI stops rotting.** Historically, custom GPU UIs rotted because you couldn't inspect hit targets in
> L50: - **Pair it with your coding agent:** Copy `skills/zerokit/` into `~/.claude/skills/`, `~/.gemini/config/skills/`, 

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 77 --> 309
    line [96, 194, 211, 223, 270, 290]
```

2026-12-21 96 → 2026-12-26 290（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c20f51567faa` · [字段定义](../../DATASET.md)*
