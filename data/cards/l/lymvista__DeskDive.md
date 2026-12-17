# lymvista/DeskDive

⭐ 2,104 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://lymvista.github.io/DeskDive/) · 个人维护 · 中文 README

**开源 Rust 桌面 agent 运行时：让任意模型毫秒级控制桌面**

DeskDive 是编译为单个 16.3 MB Rust 二进制的桌面计算机操作 agent 运行时，支持 Linux X11（Wayland 特性门控）、Windows、macOS。它将屏幕捕获、语音/文本输入接入用户自选模型（DeepSeek、Gemini Live、Ollama、OpenAI 兼容端点），规划与本地执行分离，捕获约 5.74 ms p50，控制循环约 49 ms/步；提供 deskdive mcp stdio 服务器供 Claude Code、Codex、Cursor、OpenCode 调用。安全机制包括鼠标键盘即时接管、双 Escape 停止、本地 Confirm 破坏性操作门。主要在 Linux X11 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 16.3 MB Rust 二进制，1080p 捕获 5.74 ms p50，控制循环约 49 ms/步
- 任意模型接入：DeepSeek、Gemini 4 Live、Ollama、OpenAI 兼容端点及本地 CUDA worker
- 原生 deskdive mcp stdio 服务器接入 Claude Code、Codex、Cursor、OpenCode
- 安全门：鼠标/键盘即时接管、10.74 ms 紧急停止、MCP 无法绕过的本地 Confirm 门

## 适用场景

- 让 AI agent 替我操作桌面上的浏览器与 GUI 应用
- 把桌面控制能力通过 MCP 接入我的编码助手
- 用本地 GPU 模型低延迟执行指针操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **16.3 MB native Rust open-source alternative to OpenAI Skydive. Millisecond local clicks with any model.**
> L116: Traditional screenshot-loop computer-use agents stall between every click on cloud round-trips. DeskDive separates
> L164: DeskDive is a native Rust open-source alternative to OpenAI Skydive that streams screen frames and voice or text c


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7b851586b9a8` · [字段定义](../../DATASET.md)*
