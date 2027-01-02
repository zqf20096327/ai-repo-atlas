# OskarGroth/ZeroKit

⭐ 410 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**macOS/iOS 直连 Metal 的 UI 框架，面向 agent 时代开发**

ZeroKit 提供一套直接在 Metal 上绘制窗口 UI 的 Swift 技术栈：单个根 NSView/UIView 替代嵌套视图层级，包含 120 Hz 合成器、可编程玻璃/模糊材质、14 个控件、18 个可拷贝的全屏模块，通过 SwiftPM 依赖引擎并支持 zerokit CLI 将组件源码复制进用户仓库。内置 --agent-inspect 无头检查、MCP、像素 diff 与辅助功能测试等供编码 agent 自检的机制。要求 macOS 14+/iOS 17+，MIT 许可。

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

- 单根 NSView/UIView 直绘 Metal，空闲时 0 Hz
- 14 个可复用控件 + 18 个可拷贝拥有的全屏模块
- 内置无头 agent 检查器（--agent-inspect、MCP）与 zerokit verify/lint 验证链路
- zerokit add 将控件/模块源码直接复制进用户仓库

## 适用场景

- 为 macOS/iOS 应用构建直接控制像素的自绘界面
- 让编码 agent 脚手架组件并无头验证点击与辅助功能
- 渲染 10 万级数据的图表或大文件列表

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **ZeroKit is Direct-to-Metal UI for macOS & iOS (`Radix + shadcn/ui` for Metal).**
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `066d764ecd0d` · [字段定义](../../DATASET.md)*
