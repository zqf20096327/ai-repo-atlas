# google/three-live

⭐ 675 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**为 AI 生成的 Three.js 提供沙箱执行与校验导出的工具集**

基于 Three.js r171 的沙箱运行时与 CLI 工具：在 Worker/iframe 或 Rust Boa VM 中执行不受信任或 AI 生成的 Three.js 代码，通过 MCP 工具提供无头渲染、几何 lint 校验与 .glb/.usdz 导出（无浏览器与 GPU），并在设备端将 Three.js 脚本编译为 Google Filament、Jetpack XR 与 Apple RealityKit 原生实体。附带 7 个参数化领域套件与 Web Component，支持运行时 LLM 编辑与语音选物。面向使用 AI 代理生成 3D 内容的前端与 XR 开发者。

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

- 单二进制 CLI 与 MCP stdio 服务器：无头渲染、轮廓差分、几何 lint、.glb/.usdz 转换，无需 Chrome 与 GPU
- Worker/iframe/Rust Boa VM 严格沙箱，带内存/顶点/超时配额
- 设备端编译到 Filament/Jetpack XR/RealityKit，无需 WebView
- 7 个参数化领域套件（mechanical/architecture/interior 等）在标准 Three.js 与沙箱内可用

## 适用场景

- 让 AI 编码代理生成的 Three.js 场景先经无头渲染与空间校验再交付
- 在 Web/R3F 应用中安全运行用户提交的 3D 脚本
- 在 Android/iOS/visionOS 原生应用中运行参数化 3D 内容
- 构建支持语音/图片编辑的参数化 3D 配置器

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and
> L44: |**Using an AI coding agent or CI pipeline to generate static `.glb` / `.usdz` assets**|**`three-live-cli` (CLI / M
> L59: geometry, wrong scale, or no `.usdz` export. `three-live-cli` gives any coding

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 521 --> 689
    line [535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626, 628, 633, 639, 641, 645, 649, 654, 656, 658, 675]
```

2026-12-01 535 → 2026-12-31 675（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d1351d73f1c3` · [字段定义](../../DATASET.md)*
