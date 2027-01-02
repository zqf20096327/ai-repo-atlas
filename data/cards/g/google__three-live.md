# google/three-live

⭐ 680 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**为 AI 生成的 Three.js 提供沙箱执行、MCP 校验与原生端编译的运行时**

基于 Three.js 的沙箱化 3D 运行时与工具链：面向需要安全运行 AI 生成或不可信 Three.js 代码的场景，提供 Worker/iframe 与 Rust Boa VM 两种沙箱执行环境、7 个参数化领域套件（机械/建筑/室内/家具等）、单文件 CLI 与 MCP stdio 服务（无头渲染、几何 lint、glb/usdz 导出），以及在设备端编译为 Google Filament、Jetpack XR、Apple RealityKit 与 USDZ 的原生 SDK。面向 Three.js/R3F 开发者与使用 AI 编码代理的团队。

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

- 沙箱执行不可信 Three.js：Web 用 Worker/iframe，原生与 CLI 用 Rust Boa VM
- 内置 MCP 工具集：validate/render/convert/sim/gym 等，供编码代理做无头视觉与空间校验（无 Chrome、无 GPU）
- 7 个参数化领域套件，可生成水密 CAD/室内/机械部件
- 设备端编译到 Filament、Jetpack XR SceneCore、RealityKit 与 .usdz，无需 WebView

## 适用场景

- 让 AI 编码代理生成并校验可交付的 .glb/.usdz 三维资产
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中运行参数化 3D/XR 内容
- 构建交互式参数化配置器并接入运行时 AI 编辑与语音选择

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and
> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 531 --> 691
    line [544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626, 628, 633, 639, 641, 645, 649, 654, 656, 658, 675, 678, 678]
```

2026-12-03 544 → 2027-01-02 678（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `826603ef0a80` · [字段定义](../../DATASET.md)*
