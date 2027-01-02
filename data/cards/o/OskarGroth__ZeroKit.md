# OskarGroth/ZeroKit

⭐ 500 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**macOS/iOS 直绘 Metal 的 UI 框架，面向 agent 时代开发者**

ZeroKit 是一个 Swift 编写的 macOS/iOS UI 框架：整个窗口 UI 在单一根 NSView/UIView 内直接绘制到 Metal，提供 120 Hz 合成器、可编程光学材质、GPU 矢量曲线、CoreText 文本、虚拟化列表与 14 个可复用控件。架构分两层：ZeroKitCore 等基础层经 SwiftPM 依赖，控件与整屏模块则采用复制进代码库自行维护的模式。内置面向编码 agent 的无头验证机制（--agent-inspect、MCP、zerokit verify/lint、Retina 像素对比、无障碍检查与自动化测试），并支持 SwiftUI/AppKit 混合嵌入。需 macOS 14+ 或 iOS 17+，MIT 许可。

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

- 单一根 NSView/UIView 内 Direct-to-Metal 渲染，120 Hz、空闲 0 Hz
- zerokit CLI 支持 init/add/diff/verify/lint/perf 等命令与 shadcn 式组件脚手架
- 面向编码 agent 的无头自验证：--agent-inspect、MCP、像素 diff 与无障碍检查
- 基础层 SwiftPM 依赖 + 控件/整屏模块 copy-and-own 的双层架构

## 适用场景

- 用编码 agent 脚手架并自验证定制 Metal UI 应用
- 构建需要 120 Hz 自绘渲染的 macOS/iOS 原生应用
- 渲染大规模数据可视化（如 10 万根 K 线图）
- 在 SwiftUI/AppKit 项目中嵌入自绘 Metal 视图

## 场景标签

 · 领域:软件开发/UI 框架

## 证据(README 行号)

> L24: While building Superspace, I started straight with a custom Metal renderer instead of fighting retained view hierar
> L32: 3. **Custom GPU UI stops rotting.** Historically, custom GPU UIs fell apart because you couldn't inspect hit target

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 441
    line [96, 194, 211, 223, 270, 290, 295, 325, 378, 395, 410, 410]
```

2026-12-21 96 → 2027-01-02 410（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3f79018482c7` · [字段定义](../../DATASET.md)*
