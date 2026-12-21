# google/three-live

⭐ 633 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**沙箱化 Three.js 运行时：让 AI 生成的 3D 代码可验证并编译到原生端**

基于 Three.js r171 的沙箱运行时与工具链：在 Worker/iframe 或 Rust Boa VM 中执行不可信/AI 生成的 Three.js 脚本，提供单二进制 CLI 与 MCP 工具做无头渲染、空间校验和 .glb/.usdz 导出（无需浏览器与 GPU），并可在设备上经 JNI/C FFI 编译到 Google Filament、Jetpack XR 与 Apple RealityKit。附 7 个参数化领域套件、React Three Fiber 集成与 <three-live> Web Components，支持运行时 LLM 编辑与语音选择/修改。面向 3D/Web/XR 开发者与 AI 编码 agent 用户。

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

- MCP 工具集：validate/render/convert/from_image/sim 等供编码 agent 调用
- Worker/iframe 与 Boa VM 沙箱执行不可信 Three.js，带内存/顶点/超时限额
- 无 GPU 的无头多角度渲染与空间 linting，导出 .glb/.usdz
- 设备端编译到 Filament/Jetpack XR/RealityKit，无需 WebView

## 适用场景

- 让 AI 编码 agent 生成的 Three.js 场景经过渲染与空间校验后导出资产
- 在 Web/R3F 应用中安全运行用户生成或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中运行参数化 3D/XR 内容
- 为齿轮、柜体、楼梯等领域构建参数化配置器

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and

## 星数曲线

```mermaid
xychart-beta
    title "google/three-live 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 460 --> 648
    line [475, 478, 495, 509, 516, 522, 530, 535, 538, 544, 551, 560, 565, 566, 569, 578, 581, 588, 602, 609, 612, 619, 626, 628, 633]
```

2026-11-22 475 → 2026-12-21 633（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `54b9e3ea9fe8` · [字段定义](../../DATASET.md)*
