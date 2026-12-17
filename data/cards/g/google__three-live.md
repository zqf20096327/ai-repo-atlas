# google/three-live

⭐ 612 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给 AI 与移动端的沙箱 Three.js 运行时与 MCP 校验工具**

在真实 Three.js（r171）之上提供四类机制：沙箱执行不可信/AI 生成的 Three.js 脚本（Web 端 Worker/iframe，原生与 CLI 端 Rust Boa VM，带内存/顶点/超时配额）；7 个参数化领域套件（机械/建筑/室内/科学等）；单文件 CLI 与 MCP 工具做无头渲染、空间校验与 .glb/.usdz 导出（无需 GPU）；以及设备端原生编译到 Google Filament、Jetpack XR 与 Apple RealityKit。面向需要安全运行或校验 LLM 生成 3D 内容的 Web/移动/XR 开发者。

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

- Worker/iframe 或 Boa VM 沙箱执行不可信 Three.js，带资源配额
- MCP 工具集：无头渲染、轮廓 diff、空间 lint、glb/usdz 转换
- 7 个参数化领域套件可在标准 Three.js 或沙箱内使用
- 设备端编译到 Filament/Jetpack XR/RealityKit，输出 .usdz

## 适用场景

- 让 AI 编码代理生成 3D 资产后经无头渲染与空间校验再导出
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中运行参数化 3D 内容
- 构建带运行时 AI 编辑与语音选择功能的交互式 3D 页面

## 场景标签

 · 领域:3D 图形/开发工具

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L44: |**Using an AI coding agent or CI pipeline to generate static `.glb` / `.usdz` assets**|**`three-live-cli` (CLI / M
> L63: server (`three-live-cli mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 414 --> 630
    line [432, 446, 462, 466, 475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 612]
```

2026-11-18 432 → 2026-12-17 612（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bd0ea1813159` · [字段定义](../../DATASET.md)*
