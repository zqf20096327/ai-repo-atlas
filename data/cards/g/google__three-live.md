# google/three-live

⭐ 680 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/google/three-live) · [官网](https://google.github.io/three-live/) · 组织维护

**沙盒化 Three.js 运行时：安全执行 AI 生成的 3D 场景并编译到原生**

在真实 Three.js（r171）之上提供安全沙盒执行环境：Web 端用 Worker/iframe，原生端用 Rust Boa VM 运行不可信或 AI 生成的脚本，带内存/顶点/超时配额。提供参数化领域套件（机械、建筑、室内等 7 类）、单二进制 CLI 与 MCP 工具做无头渲染与空间校验（无需 GPU），并可在设备端编译到 Google Filament、Jetpack XR、Apple RealityKit 及 GLB/USDZ。另有 <three-live> Web 组件支持运行时 LLM 编辑与语音选择。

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

- Worker/iframe 与 Rust Boa VM 沙盒执行不可信 Three.js 脚本
- MCP 工具提供无头渲染、空间 lint 与 GLB/USDZ 转换（无需 GPU）
- 7 类参数化领域套件生成水密 CAD 级部件
- 设备端编译到 Filament/Jetpack XR/RealityKit，无 WebView

## 适用场景

- 让 AI 编码代理生成并校验可用的 GLB/USDZ 资产
- 在 Web/R3F 应用中安全运行用户生成的 3D 脚本
- 在原生 Android/iOS/visionOS 应用内运行参数化 3D 内容
- 为交互式配置器提供即时重算的参数化场景

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Sandboxed Three.js for AI, Mobile, and CAD:** Execute untrusted or AI-generated **Three.js** safely on the web (in
> L29: **Three-Live** solves those four problems on top of real Three.js (`r171`):
> L32: **single-binary CLI & MCP tools** for headless visual/spatial verification and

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2f11cd72b536` · [字段定义](../../DATASET.md)*
