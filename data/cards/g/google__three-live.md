# google/three-live

⭐ 649 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**让 AI 安全生成并验证 Three.js 3D 场景的沙箱与工具链**

基于 Three.js r171 的沙箱运行时与工具链：用 Worker/iframe 或 Rust Boa VM 安全执行不可信/AI 生成的 Three.js 代码，提供 CLI 与 MCP 工具做无头渲染、空间校验和 .glb/.usdz 导出（无需浏览器或 GPU），并可在设备上编译为 Android Filament/Jetpack XR 与 iOS/visionOS RealityKit 原生代码。附 7 个参数化领域套件（机械、建筑、室内等）与 React Three Fiber 集成。面向使用 AI 编码代理生成 3D 内容的开发者与 Web/移动/XR 应用团队。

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

- 单二进制 CLI + MCP 服务器：无头渲染、空间 lint、.glb/.usdz 转换，无需 Chrome 或 GPU
- Worker/iframe/Rust Boa VM 严格沙箱执行不可信 Three.js，带内存/顶点/超时上限
- on-device 编译到 Filament/Jetpack XR/RealityKit，无需 WebView
- 7 个参数化领域套件（机械/建筑/工业/科学/室内/景观/家具）

## 适用场景

- 让 AI 编码代理生成 .glb/.usdz 资产并做视觉与空间校验
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 代码
- 在原生 Android/iOS/visionOS 应用中运行参数化 3D/XR 内容

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 480 --> 660
    line [495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626, 628, 633, 639, 641, 645]
```

2026-11-25 495 → 2026-12-24 645（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fdc82bb0bbff` · [字段定义](../../DATASET.md)*
