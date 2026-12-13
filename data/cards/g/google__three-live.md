# google/three-live

⭐ 588 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给 AI 生成与移动端场景用的沙箱化 Three.js 运行时**

基于 Three.js r171 的沙箱运行时与工具集：以 Worker/iframe（Web）和 Rust Boa VM（原生/CLI）执行不受信任的 Three.js 脚本，提供 MCP 工具做无头渲染、几何校验与 .glb/.usdz 导出（无 GPU），并提供 6 个参数化领域套件（机械/建筑/工业/科学/电子/室内）。可编译到 Google Filament、Jetpack XR、Apple RealityKit，提供 <three-live> Web Components 及运行时 AI 编辑、语音选择与图像转场景能力。面向 Web/移动/XR 开发者与使用 AI 编码代理的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Worker/iframe 与 Rust Boa VM 沙箱执行不受信任 Three.js 脚本
- MCP 工具（validate/render/convert/from_image 等）提供无头验证与导出
- 6 个参数化领域套件可生成水密齿轮、柜体、楼梯等模型
- 设备端编译到 Filament/Jetpack XR/RealityKit，无 WebView

## 适用场景

- 让 AI 编码代理生成并验证 3D 模型后导出 .glb/.usdz
- 在 Web/R3F 应用中安全运行用户生成的 3D 脚本
- 在原生 Android/iOS/visionOS 应用中运行参数化 3D 场景
- 构建交互式参数化产品配置器

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L44: |**Using an AI coding agent or CI pipeline to generate static `.glb` / `.usdz` assets**|**`three-live-cli` (CLI / M

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 371 --> 607
    line [390, 403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588]
```

2026-11-14 390 → 2026-12-13 588（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ce1e45c9dd86` · [字段定义](../../DATASET.md)*
