# luochenw/deepseek-harness-macos

⭐ 23 · Swift · MIT · 推送 2026-11-02 · [GitHub](https://github.com/luochenw/deepseek-harness-macos) · 个人维护 · 中文 README

**面向 DeepSeek Harness（dsh）的非官方原生 macOS 客户端**

以 SwiftUI/AppKit 实现的原生 macOS 客户端，为 DeepSeek Harness CLI（dsh）提供图形界面：三栏会话管理、流式输出、工具执行折叠展示、子代理会话视图、图片粘贴输入、工作区权限菜单与用量统计。Agent 推理、工具、MCP 等由内置的 Node.js 与完整 DSH runtime 提供，运行不依赖系统已装 node 或 dsh。支持从 Release 下载 Apple Silicon 安装包，或用构建脚本从源码生成自包含 App；Release 为 ad-hoc 签名、未经 notarize，首次打开需通过 Gatekeeper 确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SwiftUI/AppKit 原生实现，非 WebView/Electron 套壳
- 内置 Node.js 与完整 DSH runtime，自包含运行
- 支持会话队列/插话、子代理浮层、图片粘贴与权限分级
- Agent Profile 可同时派发 DSH、Claude Code、Codex 与 ZCode

## 适用场景

- 在 Mac 上通过原生界面运行 DeepSeek Harness agent 任务
- 后台运行 agent 并通过 Dock 角标与系统通知接收审批提醒
- 接入自定义 OpenAI 兼容端点或自部署模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: 这是一个独立的、**非官方**的 SwiftUI/AppKit 原生 macOS 客户端，面向 DSH（DeepSeek Harness）——不是把 DSH Web UI 套进 WebView 的壳。应用界面由 macOS 原生 
> L12: Agent 推理、工具、MCP、终端、文件系统与子代理仍由 DSH runtime 提供。App 内置 Node.js 和完整 DSH runtime，运行时不依赖系统已安装的 node 或 dsh。
> L115: 官方没有——DeepSeek Harness 只提供 CLI（`dsh`）和浏览器界面，都是 Node.js/TypeScript 实现。这个项目补的就是这块空缺：独立的、MIT 开源的 SwiftUI/AppKit 原生 Ap

## 星数曲线

```mermaid
xychart-beta
    title "luochenw/deepseek-harness-macos 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d822b197fd4f` · [字段定义](../../DATASET.md)*
