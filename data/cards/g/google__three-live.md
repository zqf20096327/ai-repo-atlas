# google/three-live

⭐ 626 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给 AI 生成的 Three.js 代码提供沙箱运行、校验与原生编译的工具集**

基于 Three.js r171 的沙箱化运行与编译工具链：在 Worker/iframe（Web）或 Rust Boa VM（原生/CLI）中执行不可信或 AI 生成的 Three.js 脚本，限制内存/顶点数/超时；提供 7 个参数化领域套件（机械、建筑、室内、家具等）；`three-live-cli` 以单二进制形式提供无 Chrome、无 GPU 的无头渲染、空间 lint 校验、`glb`/`usdz` 导出及 MCP stdio 服务器；并通过 JNI/C FFI 在设备上编译为 Filament/Jetpack XR/RealityKit 原生实体。面向在 Web/移动/XR 应用中运行或校验 AI 生成 3D 内容的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Worker/iframe 与 Boa VM 沙箱执行不可信 Three.js，带内存/顶点/超时配额
- MCP 服务器提供 validate/render/convert/from_image 等工具供编码代理调用
- 无头 4 视角渲染与参考图轮廓 diff 校验，无需 Chrome 或 GPU
- 设备端编译到 Filament、Jetpack XR SceneCore、RealityKit 与 USDZ，无 WebView

## 适用场景

- 让 AI 编码代理生成并通过 MCP 校验 3D 场景后导出 glb/usdz
- 在 Web 或 R3F 应用中安全运行用户生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中免 WebView 运行参数化 3D 内容
- 为齿轮、柜体、楼梯、管线等场景用参数化套件建模

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)
> L63: server (`three-live-cli mcp`).
> L30: a **strict sandbox** (Worker/iframe on web, Rust `Boa` VM on native and CLI),

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 446 --> 642
    line [462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626]
```

2026-11-20 462 → 2026-12-19 626（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0a61b41bbded` · [字段定义](../../DATASET.md)*
