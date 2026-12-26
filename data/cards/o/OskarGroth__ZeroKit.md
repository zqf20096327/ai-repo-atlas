# OskarGroth/ZeroKit

⭐ 290 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**给 Apple 平台开发者的直连 Metal 渲染 UI 组件库**

ZeroKit 是一组 Swift + Metal 代码，将 macOS/iOS 界面直接渲染到 Metal 上：核心 ZeroKitCore 不依赖 AppKit/UIKit/SwiftUI，平台宿主各用 1 个 NSView/UIView，支持 Liquid Glass 材质、120 Hz ProMotion、空闲 0 Hz、IME 与无障碍树投影。仓库含 8 个展示标签页、62 项自动化 GPU/无障碍/IME 测试、基准对比脚本，以及供编码 agent 使用的技能文件与 MCP 检查器。作者明确声明它不是 SwiftUI/AppKit/UIKit 的直接替代框架，视觉配方采取复制自有模式。提供公证后的 macOS 展示 App 下载与 iOS 模拟器构建脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ZeroKitCore 为零 AppKit/UIKit/SwiftUI 依赖的纯 Metal UI 基座，同一代码编译至 iOS 17+
- 1 个 NSView/UIView 承载全部界面，无保留视图树，空闲时 0 Hz
- 提供 62 项自动化 GPU/AX/IME 测试、无头 2× Retina 快照与 --agent-inspect/MCP 检查器
- 含 shadcn/ui 风格的复制自有配方集 ZeroKitRecipes

## 适用场景

- 在 macOS/iOS 应用中嵌入自绘 Metal 画布实现自定义控件与特效
- 用编码 agent 构建并自动化验证 GPU 界面
- 构建高密度列表、表格、日历等大规模 2D 画布界面

## 场景标签

 · 领域:Apple 平台 UI 开发/图形渲染

## 证据(README 行号)

> L16: While building Superspace, I started straight with a custom Metal renderer instead of fighting retained view hierar
> L26: ### This Is Not a UI Framework
> L42: - **Pair it with your coding agent:** Copy `skills/zerokit/` into `~/.claude/skills/`, `~/.gemini/config/skills/`, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `89144b5aae8d` · [字段定义](../../DATASET.md)*
