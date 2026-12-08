# google/three-live

⭐ 566 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**把 AI 生成的 Three.js 编译为原生 3D/XR 应用的运行时**

端侧 JIT 编译器与运行时：将 Three.js 代码在沙箱化 Rust VM 中编译，原生渲染到 Android（Filament 与 Jetpack XR SceneCore）、iOS/visionOS（RealityKit）及 WebGL2/WebXR。提供 three-live-cli（无需 GPU 的 4 联渲染对比图、空间 linter、glb/usdz 转换、从参考图生成场景）与零依赖 MCP stdio 服务器供 coding agent 调用；Web 组件支持接入任意 LLM 端点做场景编辑、语音选择与 AI 纹理。安装覆盖 JitPack、SwiftPM、Cargo、npm。README 声明非 Google 官方支持产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端侧沙箱 Rust VM 将 Three.js 编译为 Filament/RealityKit/WebXR 原生渲染
- three-live-cli 提供 headless 渲染、glb/usdz 转换与 MCP 服务器（8 个工具及 agent gym）
- Web 组件支持接入任意 Chat Completions 端点做场景编辑与语音操作
- 从照片/草图/蓝图生成场景，含空间质量门与一轮自动修复

## 适用场景

- 让 AI coding agent 生成并验证可在 Android/iOS 原生运行的 3D 场景
- 在 Web 页面嵌入可由 LLM 编辑的实时 3D/XR 场景
- 将照片或蓝图转为可运行的程序化 Three.js 场景并导出 usdz

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-First Native 3D, CAD & Spatial Computing:** On-device JIT compiler turning live, AI-generated **Three.js** into
> L26: `KHR_interactivity`) on-device in a sandboxed Rust VM and renders natively in
> L63: `three-live-cli mcp` as a zero-dependency **Model Context Protocol (MCP)** stdio

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 178 --> 601
    line [213, 322, 338, 374, 390, 403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 566]
```

2026-11-08 213 → 2026-12-08 566（+353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0ac6b5c2bc9f` · [字段定义](../../DATASET.md)*
