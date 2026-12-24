# Lkkisme/winglide

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Lkkisme/winglide) · [官网](https://winglide.dev/) · 个人维护 · 中文 README

**MCP 服务器：后台自动化 Windows 应用，不占用鼠标**

用 Rust 编写的独立 MCP 服务器，通过 Windows UI Automation 在后台点击、滚动、输入文本、操作菜单，鼠标不被占用。提供 11 个 MCP 工具、语音领航球（Alt+Q）、引导模式箭头标注，含 review/guide/auto/read-only 四级信任模式、密码字段拒绝自动化、双 Esc 紧急停止等安全机制。10 个核心工具无需 API key；视觉循环需配置本地 Ollama 或云视觉服务。支持下载 exe、Claude Desktop .mcpb 或 cargo 源码构建，仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 UI Automation 控制：0 像素鼠标移动的后台点击与文本输入
- 11 个 MCP 工具，一条命令注册到 Claude Desktop/Code、Codex、Cursor、VS Code
- 四级信任模式（guide/review/auto/read-only）与 900ms 前台回退倒计时
- 本地语音球：默认离线 Windows Speech 识别，可接 Whisper/Groq/OpenAI/Gemini

## 适用场景

- 让 Claude 等 AI agent 在后台帮我操作 Excel、Edge、记事本等 Windows 应用
- 配音领航球，边干活边用 Alt+Q 口头纠正 AI 的桌面操作
- 本地 Ollama 视觉模型驱动全离线的桌面自动化

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: Standalone Rust MCP server that automates supported Windows apps in the background via UI Automation — no Python or 
> L91: ## Connect your MCP client in one command
> L130: 10 core desktop tools require no API keys. `winglide_fast_loop` requires a configured vision provider: local Ollam

## 星数曲线

```mermaid
xychart-beta
    title "Lkkisme/winglide 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b7dc52f1aa5a` · [字段定义](../../DATASET.md)*
