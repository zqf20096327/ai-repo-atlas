# OskarGroth/ZeroKit

⭐ 395 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**面向 macOS/iOS 的直连 Metal UI 框架，支持编码代理验证**

ZeroKit 提供一套直连 Metal 渲染的 macOS/iOS UI 技术栈：单个 NSView/UIView 内实现 120 Hz 合成器、可编程光学材质、虚拟化列表与 14 个可复制使用的 UI 组件、16 个全屏示例块。框架通过 SwiftPM 分发渲染引擎，控件层为复制即拥有的源码。内置面向编码代理的无头检查器（--agent-inspect 与 MCP）、像素 diff 与可达性测试，配合 zerokit CLI 完成脚手架、组件添加与验证。要求 macOS 14+ / iOS 17+，提供公证的 macOS 演示应用与 iOS TestFlight。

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

- 单 NSView/UIView 直连 Metal 渲染，120 Hz、空闲 0 Hz
- 14 个可复制组件与 16 个全屏 block（图表、终端、看板等）
- 内置编码代理自检：--agent-inspect、MCP、像素 diff、可达性测试
- zerokit CLI 提供 init/add/verify/doctor 等命令

## 适用场景

- 为 macOS/iOS 构建直连 GPU 的自定义界面与图表
- 让编码代理生成 UI 组件并自动验证点击与可达性
- 在 SwiftUI/AppKit 应用中嵌入 Metal 渲染画布

## 场景标签

 · 领域:开发者工具/UI 框架

## 证据(README 行号)

> L17: **ZeroKit is Direct-to-Metal UI for macOS & iOS (`Radix + shadcn/ui` for Metal).**
> L32: 3. **Custom GPU UI stops rotting.** Historically, custom GPU UIs fell apart because you couldn't inspect hit target
> L38: The hard substrate (`ZeroKitCore`, thin 1-view macOS/iOS hosts, and headless verification) is small, readable, zero

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 67 --> 424
    line [96, 194, 211, 223, 270, 290, 295, 325, 378, 395]
```

2026-12-21 96 → 2026-12-31 395（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f1fe15952123` · [字段定义](../../DATASET.md)*
