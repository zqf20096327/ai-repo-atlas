# OskarGroth/ZeroKit

⭐ 194 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**面向 agentic 时代的 Apple 平台直连 Metal UI 展示项目**

ZeroKit 是一套 Swift + Metal 编写的直接渲染到 GPU 的 UI 实现与展示应用：macOS/iOS 界面在单个 NSView/UIView 内绘制，无保留视图树，支持 120 Hz 渲染、空闲 0 Hz 挂起、Lazy NSAccessibility/VoiceOver 投影。展示包含 40 年 Apple UI 形态变换、破碎窗口物理、Liquid Glass 工具栏、100 MB Markdown 列表、1M 单元格表格等场景，并附与 AppKit/SwiftUI 的隔离基准应用。代码以可复制源码片段形式提供，配套 47 项自动化 GPU/AX/IME 测试及供编码 agent 检查 UI 的 CLI/MCP 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 NSView/UIView 内直连 Metal 渲染，零保留视图树、空闲 0 Hz
- 提供 --agent-inspect CLI 与 zerokit-mcp.py 供编码 agent 检查命中区域与无障碍树
- 47 项自动化 GPU/AX/IME 测试与 headless Retina 截图验证
- ZeroKitCore 零 AppKit/UIKit/SwiftUI 依赖，macOS/iOS 同核编译

## 适用场景

- 在现有 app 中嵌入一块 120 Hz 可控的 Metal UI 画布
- 复制单个子系统（Liquid Glass 着色器、GlyphAtlas、Markdown 布局引擎）到自己的项目
- 让编码 agent 生成并自查自定义 GPU UI 代码

## 场景标签

 · 领域:Apple 平台 UI/图形开发

## 证据(README 行号)

> L38: - **Pair it with your coding agent:** Copy `skills/zerokit/` into `~/.claude/skills/`, `~/.gemini/config/skills/`, 
> L30: The point is the opposite: every piece of `ZeroKitCore` is small, readable, zero-dependency Swift + Metal that your

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 87 --> 203
    line [96, 194]
```

2026-12-21 96 → 2026-12-22 194（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6d51ab0d5e31` · [字段定义](../../DATASET.md)*
