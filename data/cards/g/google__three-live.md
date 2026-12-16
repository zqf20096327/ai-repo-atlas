# google/three-live

⭐ 612 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**面向 AI 与移动端的沙箱 Three.js 运行时与 MCP 验证工具**

基于 Three.js r171 的沙箱化运行时：在 Worker/iframe 或 Rust Boa VM 中执行不受信任或 AI 生成的 Three.js 脚本，提供参数化领域套件（机械、建筑、室内等 7 类），并通过单文件 CLI 与 MCP 工具做无 GPU 的无头渲染、空间检查与 .glb/.usdz 导出；还可将 Three.js 代码在设备上编译为 Filament/Jetpack XR 与 RealityKit 原生实体。面向使用 AI 编码代理生成 3D 内容的开发者，以及需要在 Web/原生应用中安全承载生成脚本的团队。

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

- MCP 工具集：validate/render/convert/from_image/gym 等供编码代理调用
- Worker/iframe 与 Boa VM 双沙箱执行不受信任 Three.js 脚本
- 7 个参数化领域套件可在原生 Three.js 与沙箱内使用
- 设备端编译到 Filament、Jetpack XR、RealityKit 与 USDZ，无 WebView

## 适用场景

- 让 AI 编码代理生成并验证 .glb/.usdz 3D 资产
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中承载参数化 3D/XR 内容
- 通过语音或图像对 3D 场景做运行时编辑

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and
> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)
> L63: server (`three-live-cli mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 403 --> 631
    line [422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612]
```

2026-11-17 422 → 2026-12-16 612（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `226edfd6145c` · [字段定义](../../DATASET.md)*
