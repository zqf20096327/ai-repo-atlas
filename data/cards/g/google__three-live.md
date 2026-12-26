# google/three-live

⭐ 654 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**给 AI 生成 Three.js 场景的沙箱运行时与 MCP 验证导出工具**

基于 Three.js（r171）的沙箱运行时与工具链：在 Worker/iframe 或 Rust Boa VM 中隔离执行不可信/AI 生成的 Three.js 代码，提供内存/顶点/超时上限；附 CLI 与 MCP 服务器（validate/render/convert 等工具）做无头渲染与几何检查，并支持导出 .glb/.usdz 及编译到 Filament、RealityKit、Jetpack XR。含 7 个参数化领域套件，面向 Web/R3F 开发者与原生移动端开发者。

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

- CLI/MCP 提供 headless 渲染与空间 lint 验证，无需 Chrome 或 GPU（L60-63）
- Worker/iframe/Rust Boa VM 沙箱执行不可信脚本并注入宿主场景（L120-125）
- 设备端编译到 Filament、Jetpack XR、RealityKit 与 .usdz（L145-159）
- 7 个参数化领域套件（mechanical/architecture/interior 等）
- Web 组件内置 LLM 编辑：语音选物、Image-to-Scene（L186, L236）

## 适用场景

- 让 AI coding agent 生成并验证 .glb/.usdz 三维资产
- 在 Web/R3F 应用中安全运行用户或 AI 生成的 Three.js 脚本
- 在 Android/iOS/visionOS 原生应用中免 WebView 运行参数化 3D
- 构建交互式参数化配置器

## 场景标签

 · 领域:3D 图形/开发工具

## 证据(README 行号)

> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and
> L63: server (`three-live-cli mcp`).
> L176:     ai-endpoint="https://your-backend.example/chat" ai-model="gemini-2.5-flash">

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `633e87720278` · [字段定义](../../DATASET.md)*
