# FlameskyDexive/XEngine

⭐ 64 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FlameskyDexive/XEngine) · 个人维护 · 中文 README

**AI 原生开源 C# 2D/3D 游戏引擎，Agent 可读写工程**

以纯 C# 编写、运行于 .NET 11/CoreCLR 的开源（MIT）实时 2D/3D 游戏引擎，包含运行时、编辑器与工具链，采用 GameObject + MonoBehaviour 组件化模型。核心设计是把 AI Agent 作为一等公民：MCP 内建于内核，提供 127 个离线 Host 工具加 20+ 编辑器运行时工具，带风险分级、dryRun 预演与幂等键；场景、预制体、Shader Graph 等资产全部为可 diff 的文本格式。渲染提供一套 RHI 七个后端（D3D12/D3D11/Vulkan/OpenGL/Metal/WebGPU/WebGL2）。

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

- 双 MCP 通道内建 AI 工具面（127 离线工具 + 20+ 编辑器运行时工具，四级 RiskLevel、dryRun）
- 全部源资产为 git diff 可读文本，Agent 可安全编辑
- 一套 RHI 七个图形后端，含实时 GI、Virtual Geometry、硬件光线追踪与 Shader Graph
- 微信/抖音小游戏链路已验收：WebGL2 渲染、四阶段首屏加载、AssetBundle 分包

## 适用场景

- 用 C# 组件化工作流开发 2D/3D 游戏
- 让 MCP 客户端中的 Agent 读取和编辑游戏场景、资产与代码
- 面向微信/抖音小游戏平台构建并分发游戏
- Windows/Linux/macOS/Android 多平台打包发布

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L38: XEngine 是一个**开源（MIT 协议）的实时 2D/3D 引擎** —— 运行时、编辑器与工具链 —— 全部以现代 C#
> L45: - **引擎把 AI Agent 当作一等公民设计。** MCP 内建于内核而非外挂插件。Agent 可以读取和编辑场景、

## 星数曲线

```mermaid
xychart-beta
    title "FlameskyDexive/XEngine 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 66
    line [37, 40, 52, 57, 64]
```

2026-12-26 37 → 2027-01-01 64（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0c804b626cb3` · [字段定义](../../DATASET.md)*
