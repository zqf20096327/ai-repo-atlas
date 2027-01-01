# cjosn/babywhale

⭐ 22 · Dart · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cjosn/babywhale) · [官网](https://github.com/cjosn/babywhale/releases/latest) · 个人维护 · 中文 README

**Android 上的 DeepSeek Harness 客户端：手机本地运行 AI 引擎与工具链**

基于 Flutter 的 Android 应用，通过免 Root 的 PRoot Ubuntu 24.04 环境在手机本机运行 DSH（DeepSeek Harness）引擎与 Node.js 24，内置 Blender 4.5.1、Sculta 3D、Chromium 自动化浏览器、终端、MCP、插件与语音输入（Sherpa-ONNX 离线 ASR）。数据保留在设备本地，也可经 SSH/DSH Remote 连接电脑上的 DSH。v1.9.5 支持多 Agent 后端选择（DSH、Claude Agent、Codex、Antigravity、Pi 及 ACP 接入）。提供 arm64 APK 安装包，源码构建需 Flutter、JDK 17、Android SDK 36。代码以 AGPL-3.0 发布，sdk/ 与 examples/ 为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 Root PRoot Ubuntu 24.04 本机引擎，内置 DSH 0.2.2-rc.5 与 Node.js 24
- 本机 Blender 4.5.1 LTS 建模渲染与 Sculta 3D 参数化 CAD 协同
- 6 个预装系统插件，含 CDP 自动化浏览器与手机无障碍操控
- 多 Agent 后端：DSH/Claude Agent/Codex/Antigravity/Pi 及 ACP 接入

## 适用场景

- 在手机本地运行 AI agent 完成文件、终端与自动化任务
- 用对话驱动手机本机 Blender 建模与渲染输出 3D/MP4 成片
- 通过 SSH 把手机当作客户端遥控电脑上的 DSH
- 离线语音输入与对话朗读的移动 AI 工作台

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: 手机上的 AI 客户端大多只是个壳：模型在云端，工具在云端，你的文件、终端、项目全都不在。大肥鱼走的是另一条路——**把一个完整的 DeepSeek Harness 引擎与 Linux 开发/创作环境塞进 Android**。
> L3: **把 DeepSeek Harness 装进手机。**

## 星数曲线

```mermaid
xychart-beta
    title "cjosn/babywhale 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 23
    line [7, 8, 9, 10, 11, 12, 18, 20, 21, 22, 22]
```

2026-12-16 7 → 2027-01-01 22（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `27467729f0bb` · [字段定义](../../DATASET.md)*
