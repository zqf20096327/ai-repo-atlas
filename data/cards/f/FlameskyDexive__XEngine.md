# FlameskyDexive/XEngine

⭐ 64 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FlameskyDexive/XEngine) · 个人维护 · 中文 README

**为游戏开发者提供纯 C# 的 AI 原生 2D/3D 游戏引擎**

以现代 C# 编写、运行于 .NET 11/CoreCLR 的开源实时 2D/3D 游戏引擎，含运行时、编辑器与工具链，采用 GameObject+MonoBehaviour 组件化模型。引擎将 AI Agent 作为内建设计：MCP 通道内建于内核，提供 127 个离线 Host 工具与 20+ 编辑器运行时工具，Agent 可读取编辑场景、资产并运行工程验证。资产全部为可 diff 文本。支持 Windows/Linux/macOS 桌面与微信/抖音小游戏，鸿蒙与 iOS 链路标注进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 MCP 通道：127 个 CLI 工具 + 20+ 编辑器运行时工具，带风险分级与 dryRun 预演
- 一套 RHI 抽象层支持七个图形后端（D3D12/D3D11/Vulkan/OpenGL/Metal/WebGPU/WebGL2）
- 场景、预制体、Shader Graph 等资产全部为 git diff 可显示的文本
- MIT 协议开源，基于 Prowl Game Engine 核心架构演进

## 适用场景

- 用 AI 编程助手通过提示词创建和修改游戏工程
- 开发需发布到微信/抖音小游戏平台的 2D/3D 游戏
- 基于组件化工作流开发桌面端 3D 游戏并需要实时全局光照

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L55: XEngine 是一个**开源（MIT 协议）的实时 2D/3D 引擎** —— 运行时、编辑器与工具链 —— 全部以现代 C#
> L62: - **引擎把 AI Agent 当作一等公民设计。** MCP 内建于内核而非外挂插件。Agent 可以读取和编辑场景、

## 星数曲线

```mermaid
xychart-beta
    title "FlameskyDexive/XEngine 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 66
    line [37, 40, 52, 57, 64, 64]
```

2026-12-26 37 → 2027-01-02 64（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f67caf8a2f2f` · [字段定义](../../DATASET.md)*
