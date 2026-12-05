# google/three-live

⭐ 560 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给开发者提供把 AI 生成的 Three.js 编译为原生 3D/XR 的运行时**

端上 JIT 编译器与运行时：将标准 Three.js 代码（含 CSG、userData.xr、KHR_interactivity）在沙箱 Rust VM 中编译，渲染到 Android 的 Google Filament/Jetpack XR SceneCore、iOS 与 visionOS 的 Apple RealityKit、以及 WebGL2/WebXR。面向 LLM 与开发者，因其写简洁 Three.js 而非平台原生 3D 代码。提供 Android/iOS/CLI/Web 四种快速上手路径；CLI 可无 GPU 渲染 4-up 校验图、编译为 .glb/.usdz，并作为 MCP stdio 服务器供 AI 编码代理调用；Web 端 Web 组件支持任意 Chat Completions 兼容后端驱动场景编辑、语音选择与图片转场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一份 Three.js 代码编译运行于 Android Filament/Jetpack XR、iOS/visionOS RealityKit 与 WebGL2/WebXR
- three-live-cli 可作为零依赖 MCP stdio 服务器，提供校验、渲染、转换、from-image 等工具及 agent gym
- 场景编辑沙箱内先编译、失败自动修复一次后再热替换
- 支持 Chat Completions/Realtime WebSocket 协议的任意后端驱动 AI 编辑与语音交互

## 适用场景

- 让 LLM 生成 Three.js 场景并渲染为 Android/iOS 原生 3D 或 AR
- AI 编码代理通过 MCP 工具校验与编译生成的场景
- 网页中嵌入可用自然语言/语音编辑的 3D 场景查看器
- 从照片、草图或蓝图生成可运行的程序化 Three.js 场景

## 场景标签

`代码生成` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-First Native 3D, CAD & Spatial Computing:** On-device JIT compiler turning live, AI-generated **Three.js** into
> L63: `three-live-cli mcp` as a zero-dependency **Model Context Protocol (MCP)** stdio
> L23: LLMs and developers excel at writing concise **Three.js** code—not hundreds of

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 179 --> 594
    line [213, 322, 338, 374, 390, 403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560]
```

2026-11-08 213 → 2026-12-05 560（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `578a0ad3bd54` · [字段定义](../../DATASET.md)*
