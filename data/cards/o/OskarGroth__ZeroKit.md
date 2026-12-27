# OskarGroth/ZeroKit

⭐ 325 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**面向 macOS/iOS 的 Direct-to-Metal UI 库与展示应用**

ZeroKit 提供 Swift + Metal 的 UI 基底（ZeroKitCore/ZeroKitMac/ZeroKitIOS/Recipes/TestKit/CLI），在单个 NSView/UIView 内渲染控件，接入 IME、VoiceOver、菜单等系统服务；附 113 项自动化 GPU/AX/IME/计算/契约测试、golden PNG 对比、Metal DevTools 与 zerokit CLI（init/add/verify 等）。定位为非 SwiftUI/AppKit 替代品的可复制自有基底，主要面向以 coding agent 协作的 Apple 平台开发者；需要 Apple Silicon/iOS 17+ 环境。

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

- 单个 NSView/UIView 内 Direct-to-Metal 渲染，idle 0 Hz
- 113 项自动化 GPU/AX/IME/契约测试与 headless 验证（zerokit verify --json）
- shadcn 风格 agent CLI（init/add/diff/atoms/blueprints/verify/doctor）
- 内置 --agent-inspect 与 zerokit-mcp.py 供 coding agent 自检

## 适用场景

- 以 coding agent 构建和维护 Metal GPU UI 应用
- 需要 120 Hz 自绘画布与 Liquid Glass 材质的 macOS/iOS 界面
- 为自定义 GPU UI 提供 headless 测试与像素对比

## 场景标签

 · 领域:Apple 平台 UI 框架/图形

## 证据(README 行号)

> L17: **ZeroKit = Direct-to-Metal UI for macOS & iOS (`Radix + shadcn/ui for Metal`).**
> L38: The point is the opposite: every piece of `ZeroKitCore` is small, readable, zero-dependency Swift + Metal that your
> L76: - **Pair it with your coding agent:** Copy `skills/zerokit/` into `~/.claude/skills/`, `~/.gemini/config/skills/`, 

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 77 --> 314
    line [96, 194, 211, 223, 270, 290, 295]
```

2026-12-21 96 → 2026-12-27 295（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6f2e3383c185` · [字段定义](../../DATASET.md)*
