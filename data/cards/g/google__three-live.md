# google/three-live

⭐ 602 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**为 AI 生成的 Three.js 场景提供沙箱、MCP 验证与原生端编译**

基于 Three.js r171 的沙箱运行与编译层：在 Worker/iframe 或 Rust Boa VM 中隔离执行不受信任或 AI 生成的 Three.js 脚本，提供参数化领域套件（机械/建筑/工业/科学/室内 5 类），并通过单二进制 CLI 与 MCP 工具做无头渲染、空间校验和 .glb/.usdz 导出（无需 GPU），可跨 JNI/C FFI 在设备端编译为 Google Filament、Jetpack XR 与 Apple RealityKit 原生实体。面向需要安全运行 LLM 生成 3D 代码的 Web/原生应用开发者与 AI 编码 agent 使用者。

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

- 单二进制 CLI 提供无头 4 视角渲染、参考图轮廓差异比对与空间 linting，无 Chrome/GPU 依赖
- 内置 8+ MCP 工具（validate/render/convert/from_image/sim/gym 等）供编码 agent 调用
- Worker/iframe 或 Boa VM 沙箱执行不受信任脚本，带内存/顶点/超时上限
- 设备端编译到 Filament、Jetpack XR SceneCore、RealityKit 与 .usdz，无 WebView

## 适用场景

- 让 AI 编码 agent 在 CI 中生成并校验 .glb/.usdz 3D 资产
- 在 Web/R3F 应用中安全运行用户生成或 LLM 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中运行参数化 3D/XR 内容
- 构建交互式参数化产品配置器与室内/机械场景

## 场景标签

 · 领域:3D 开发工具链/AI 代码验证

## 证据(README 行号)

> L56: ### 1. Give AI coding agents visual & spatial verification (`three-live-cli` & MCP)
> L63: server (`three-live-cli mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 384 --> 621
    line [403, 422, 432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602]
```

2026-11-15 403 → 2026-12-14 602（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `5db1ecbc0cea` · [字段定义](../../DATASET.md)*
