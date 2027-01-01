# OskarGroth/ZeroKit

⭐ 410 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**macOS/iOS 直绘 Metal 的 UI 框架，支持 AI 可验证测试**

ZeroKit 是面向 macOS 14+ 与 iOS 17+ 的 direct-to-Metal UI 框架：在单个根 NSView/UIView 内直接绘制全部窗口 UI，提供 120 Hz 合成器（空闲 0 Hz）、可编程玻璃/模糊材质、GPU 矢量曲线、CoreText 文本、Flex 布局、虚拟化列表，同时接入 IME、VoiceOver、菜单等原生系统服务。架构上分为 SwiftPM 依赖的 ZeroKitCore 引擎、平台宿主、可复制源码的组件库（14 个控件）与全屏模块（17 个 blocks），配套 zerokit CLI 提供 init/add/verify/lint 等命令。面向希望在 coding agent 辅助下自行掌控渲染层与像素的开发者。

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

- 单根 NSView/UIView 直绘 Metal，120 Hz 渲染、空闲 0 Hz
- headless agent inspector（--agent-inspect 与 MCP）、Retina 像素 diffing 与 160 项自动化测试
- SwiftPM 引擎依赖 + 控件/全屏模块 copy-and-own 的使用模式
- 14 个可复用控件与 17 个全屏 blocks，经 zerokit add 复制到应用仓库

## 适用场景

- 为 macOS/iOS 应用构建自定义 GPU 渲染 UI 与 120 Hz 画布
- 让 coding agent 脚手架组件并通过 headless 验证保持 UI 健康
- 复制开源控件或全屏模块（图表、终端、看板）后自行定制

## 场景标签

 · 领域:软件开发/UI 框架

## 证据(README 行号)

> L17: **ZeroKit is Direct-to-Metal UI for macOS & iOS (`Radix + shadcn/ui` for Metal).**
> L32: 3. **Custom GPU UI stops rotting.** Historically, custom GPU UIs fell apart because you couldn't inspect hit target

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 65 --> 441
    line [96, 194, 211, 223, 270, 290, 295, 325, 378, 395, 410]
```

2026-12-21 96 → 2027-01-01 410（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `dcacb46be53f` · [字段定义](../../DATASET.md)*
