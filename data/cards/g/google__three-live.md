# google/three-live

⭐ 628 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**为 AI 生成的 Three.js 提供沙箱、MCP 验证与原生编译的运行时**

在真实 Three.js（r171）之上提供四类机制：Web 端 Worker/iframe 与原生端 Rust Boa VM 的脚本沙箱（带内存/顶点/超时配额）、面向机械/建筑/家居等 7 个领域的参数化套件、无头 CPU 渲染与几何校验的 CLI/MCP 工具（无需 Chrome 或 GPU），以及通过 JNI/C FFI 在设备上编译到 Google Filament、Jetpack XR、Apple RealityKit 并导出 GLB/USDZ。提供 npm 包、Web 组件与 Android/iOS SDK，含运行时 LLM 编辑与语音选择能力。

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

- Worker/iframe 与 Rust Boa VM 沙箱执行不可信/AI 生成的 Three.js
- 无头渲染、空间 linting 与 .glb/.usdz 导出的 MCP 工具（无 GPU 依赖）
- 7 个参数化领域套件（机械/建筑/室内/家具等）
- 设备端原生编译到 Filament/Jetpack XR/RealityKit，无需 WebView

## 适用场景

- 用 AI 编码代理生成并验证 .glb/.usdz 静态 3D 资产
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中承载参数化 3D/XR 内容
- 构建交互式参数化产品配置器

## 场景标签

 · 领域:3D 开发工具/空间计算

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 446 --> 642
    line [462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626]
```

2026-11-20 462 → 2026-12-19 626（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5b867852beec` · [字段定义](../../DATASET.md)*
