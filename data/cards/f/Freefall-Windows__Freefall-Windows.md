# Freefall-Windows/Freefall-Windows

⭐ 3 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Freefall-Windows/Freefall-Windows) · [官网](https://github.com/Freefall-Windows/Freefall-Windows/releases/download/v0.2.0/freefall-win-v0.2.0.zip) · 个人维护

**Windows 桌面语音+屏幕流 computer-use agent 的 Rust 移植版**

对开源项目 Freefall（walidboulanouar/freefall）的 Rust Win32/DXGI 桌面移植：通过 DXGI 帧差只发送变化的屏幕区域给规划模型，配合约 736ms 的快速决策循环执行鼠标键盘操作。后端可选 OpenAI、Anthropic、Gemini、OpenRouter 或本地 Ollama。提供 Dry-run（仅渲染计划动作）、Background（窗口内操作）与 Drive（完整事件派发）三种模式，配 Esc 双击硬停止与语音捕获设备配置，通过 cargo 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DXGI 帧差只上传变化区域，默认 Dry-run 确认后才派发真实 SendInput 点击
- 规划模型 + ~736ms 快速决策循环的双路由机制
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/本地 Ollama 后端
- Esc 双击硬停止与语音捕获设备配置

## 适用场景

- 让 AI 在 Windows 桌面上先以 Dry-run 预演点击方案再实际执行
- 使用本地 Ollama 后端在本地运行语音+屏幕 agent
- 在固定窗口内后台执行自动化桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Rust** Win32 / DXGI desktop port planner for **Freefall** (`walidboulanouar/freefall`)—the open-source voice-and-s
> L11: - **DXGI Frame Diff & Safety Gate (`src/screen_loop.rs`)** — ships only changed display regions to the planner mode


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ae82481291cc` · [字段定义](../../DATASET.md)*
