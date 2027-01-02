# FlameskyDexive/XEngine

⭐ 76 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FlameskyDexive/XEngine) · 个人维护 · 中文 README

**面向游戏开发者的纯 C# AI 原生 2D/3D 游戏引擎**

以 MIT 协议开源的实时 2D/3D 游戏引擎，运行时、编辑器与工具链全部用 C# 编写，运行于 .NET 11/CoreCLR，采用 GameObject+MonoBehaviour 组件化模型。内置 127 个离线 MCP Host 工具与 20+ 编辑器运行时工具，供 AI Agent 读写场景、资产与代码；场景、预制体等着色器资产均为可 diff 的文本。支持 D3D12/D3D11/Vulkan/OpenGL/Metal/WebGPU/WebGL2 七个后端，平台覆盖 Windows/Linux/macOS/Android 及微信/抖音小游戏，鸿蒙与 iOS 链路处于进行中状态。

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

- 内建 MCP 双通道：127 个离线工具加 20+ 编辑器运行时工具，四级风险分级与 dryRun 预演
- 场景、预制体、Shader Graph 等资产全部为可 git diff 的文本格式
- 一套 RHI 对接七个图形后端，含 Virtual Geometry 分页流送与 Surface Cache 实时 GI
- 微信/抖音小游戏适配：AssetBundle 分包、ASTC/ETC2 纹理协商、LRU 磁盘缓存

## 适用场景

- 用纯 C# 开发跨 PC 与小游戏平台的 2D/3D 游戏
- 让 AI 编程助手通过 MCP 工具创建和修改游戏工程
- 搭建带实时全局光照与虚拟几何体流送的 3D 场景
- 基于 DOTS/ECS 开发大规模实体的大世界玩法

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L73: XEngine 是一个**开源（MIT 协议）的实时 2D/3D 引擎** —— 运行时、编辑器与工具链 —— 全部以现代 C#
> L80: - **引擎把 AI Agent 当作一等公民设计。** MCP 内建于内核而非外挂插件。Agent 可以读取和编辑场景、
> L115: |**Windows**|✅ 已发布|`.exe` 安装包与 `.zip`；编辑器与播放器（D3D12 / D3D11 / Vulkan / OpenGL；`wgpu_native` 仅含 `win-x64`）|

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6d923aa34cfc` · [字段定义](../../DATASET.md)*
