# google/three-live

⭐ 656 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给 AI 与移动端提供沙箱化 Three.js 执行与原生编译工具链**

在真实 Three.js（r171）之上提供运行与验证层：Web 端以 Worker/iframe 沙箱、原生端以 Rust Boa VM 执行不受信任或 AI 生成的 Three.js 代码；提供 CLI 与 MCP 工具做无头渲染、几何边界检查及 .glb/.usdz 导出（无需 GPU）；含 7 个参数化领域套件（机械、建筑、室内等）；支持在设备上编译为 Google Filament、Jetpack XR、Apple RealityKit 与 USDZ，并提供 <three-live> Web 组件支持运行时 LLM 编辑与语音选择。面向需要安全运行/验证 AI 生成 3D 内容的开发者。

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

- CLI/MCP 工具链：无头渲染、空间 lint、.glb/.usdz 转换，无需 Chrome 与 GPU
- Worker/iframe 与 Rust Boa VM 双沙箱执行不受信任 Three.js
- 7 个参数化领域套件可在标准 Three.js 与沙箱内使用
- 设备端编译到 Filament、Jetpack XR、RealityKit 与 USDZ，无 WebView

## 适用场景

- 让 AI 编码 agent 生成并验证可导出的 3D 资产
- 在 Web/R3F 应用中安全运行用户生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中嵌入参数化 3D/XR 内容
- 通过语音或图像在运行时编辑 3D 场景

## 场景标签

`代码生成` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and
> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 503 --> 667
    line [516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626, 628, 633, 639, 641, 645, 649, 654]
```

2026-11-27 516 → 2026-12-26 654（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `33afc73c11c8` · [字段定义](../../DATASET.md)*
