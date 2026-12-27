# GeekLuffy/ZeroDrag

⭐ 44 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/GeekLuffy/ZeroDrag) · [官网](https://zerodrag.pro) · 个人维护

**Windows/Linux 语音+屏幕桌面自动化 agent，可本地离线运行**

纯 Rust 编译的单一可执行文件桌面 agent：通过语音或文本指令驱动 Windows 11 与 Linux x86_64 桌面，执行打开应用、控制媒体、搜索、截屏、UI 自动化点击等操作。内置本地快速路径（常见命令 0 API 调用）、Fast/Smart 双槽模型路由、BYOK 与离线本地模型支持、截图前密码涂黑、四级风险确认门与双 Esc 紧急停止，并提供 --mcp 模式的 9 个 stdio 工具供外部 agent 客户端调用。提供 Windows/Linux 预编译二进制，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一原生二进制（Windows ~5.6 MB / Linux ~7.1 MB），常见命令本地 <50 ms 执行
- BYOK 接入 Gemini/OpenAI/Anthropic/OpenRouter 等，或离线使用 Ollama/LM Studio/vLLM
- 密码字段在截图编码前涂黑，API key 存于 OS keyring
- Drive/Dry-Run/Guide 三种模式与四级风险确认门

## 适用场景

- 用语音或文字指令让 agent 代为操作 Windows/Linux 桌面应用
- 离线环境下用本地模型驱动桌面自动化
- 通过 MCP 把桌面控制能力接入 Claude Code、Cursor 等 agent 客户端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  A fast, open-source Windows 11 &amp; Linux x86_64 (X11/Wayland) alternative to OpenAI Skydive — a voice-and-screen
> L57: - **Three Modes & Local Permissions**
> L90: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "GeekLuffy/ZeroDrag 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 25 --> 45
    line [26, 38, 42, 44]
```

2026-12-23 26 → 2026-12-27 44（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3fcdb59b84af` · [字段定义](../../DATASET.md)*
