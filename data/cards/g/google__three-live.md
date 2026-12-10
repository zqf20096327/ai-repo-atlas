# google/three-live

⭐ 578 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**面向 AI 生成 Three.js 场景的本地 JIT 编译与原生 3D 渲染运行时**

在设备端沙箱 Rust VM 中将标准 Three.js 代码即时编译为各平台原生渲染：Android 走 Google Filament 与 Jetpack XR SceneCore，iOS/visionOS 走 Apple RealityKit，Web 走 WebGL2/WebXR。提供 three-live-cli 做无 GPU 的 4-up 校验渲染、空间 linter、编译为 .glb/.usdz、从参考图像生成场景，并可作为零依赖 MCP stdio 服务器接入 agent；Web 端支持任意 LLM 编辑场景并附带语音选择与编辑功能。安装覆盖 JitPack、SwiftPM、Cargo、npm。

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

- 设备端 JIT 编译 Three.js 并原生渲染到 Filament/RealityKit/WebXR
- three-live-cli 无 GPU 校验渲染、空间 linter 与 .glb/.usdz 转换
- 零依赖 MCP 服务器（含 agent gym 与 8 个工具）供 AI 编码代理使用
- Web 组件支持任意 LLM 编辑场景、语音选择/编辑与图像转场景

## 适用场景

- 让 AI 编码代理生成并校验可原生运行的 3D 场景
- 在 Android/iOS 上以 Three.js 代码开发 XR 空间应用
- 把照片、草图或蓝图转为可运行的程序化 3D 场景
- 在网页中让终端用户通过对话或语音修改 3D 场景

## 场景标签

 · 领域:3D/空间计算开发工具

## 证据(README 行号)

> L3: **AI-First Native 3D, CAD & Spatial Computing:** On-device JIT compiler turning live, AI-generated **Three.js** into
> L61: `three-live-cli mcp` as a zero-dependency **Model Context Protocol (MCP)** stdio
> L22: lines of platform-specific native 3D, shader, and AR boilerplate. **Three-Live**

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 297 --> 603
    line [322, 338, 374, 390, 403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578]
```

2026-11-11 322 → 2026-12-10 578（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `51d573021a68` · [字段定义](../../DATASET.md)*
