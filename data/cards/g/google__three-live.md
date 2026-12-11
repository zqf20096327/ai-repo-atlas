# google/three-live

⭐ 578 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**把 AI 生成的 Three.js 编译为原生 3D/XR 应用的运行时**

Three-Live 是一个端上 JIT 编译器与运行时，将标准 Three.js 代码（Mesh、CSG、userData.xr、KHR_interactivity）在沙箱 Rust VM 中编译，并渲染到 Android 的 Google Filament 与 Jetpack XR、iOS/visionOS 的 RealityKit，以及 WebGL2/WebXR。面向开发者和 AI coding agents：提供 Android/iOS/CLI/Web 四条快速上手路径，CLI 可无 GPU 渲染 4-up 对比图、运行空间 linter、编译为 .glb/.usdz，并可作为 MCP stdio server 接入多种 agent 客户端；Web 端支持任意 LLM 编辑场景、语音选择/编辑、图片转场景与 AI 纹理，编译失败时沙箱内自动修复后再热替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端上沙箱 Rust VM 编译 Three.js 到 Filament/RealityKit/WebXR 原生渲染
- three-live-cli 与 MCP server 提供 8+ 工具（验证/渲染/转换/from-image/gym）供 agent 调用
- from-image 支持从照片/草图/蓝图生成场景并带质量门与一轮自动修复
- Chat Completions 协议接入自有后端代理，API key 保留在服务端

## 适用场景

- 让 AI agent 生成并验证可运行的原生 3D/XR 场景
- 将同一 Three.js 代码同时部署到 Android、iOS 与 Web
- 通过语音或对话让终端用户修改 3D 场景
- 从照片或设计稿生成可交互的 Three.js 场景

## 场景标签

`代码生成` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L21: LLMs and developers excel at writing concise **Three.js** code—not hundreds of
> L22: lines of platform-specific native 3D, shader, and AR boilerplate. **Three-Live**
> L100: reshape a scene with **any LLM**: every edit is compiled in the sandbox first,

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 314 --> 602
    line [338, 374, 390, 403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 578]
```

2026-11-12 338 → 2026-12-11 578（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `87c174f81b5a` · [字段定义](../../DATASET.md)*
