# vcaesar/codg

⭐ 49 · Go · 推送 2026-11-26 · [GitHub](https://github.com/vcaesar/codg) · [官网](https://atomai.cc) · 个人维护 · 中文 README

**终端 AI agent 编排 CLI：多 provider 接入、异步并发多代理**

以 Go 编写的 AI 代理运行 CLI/TUI 工具：在项目目录初始化后通过斜杠命令与会话交互，支持异步并发多代理、代理团队、自定义 Agent/SKILL.md 技能与 MCP 服务器接入，提供 TUI、Web UI（端口 4096）、桌面应用与 vscode/zed 扩展。接入 100+ API provider 与自定义 URL，本地模型经 openai-compat/claude-compat 或 llama.cpp 配置连接；语音引擎（whisper.cpp/funasr/qwen3-asr）需通过 /run install 另行安装。README 附与多款同类 CLI 的内存占用对比表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 接入（100+ API/Pro provider 与自定义 URL）及本地模型连接
- 异步并发多代理系统与代理团队支持，TUI 中切换会话与查看 diff
- MCP 服务器、Skills（SKILL.md）与 codg.toml 配置系统
- Telegram 等 messaging channel 与 Claude Code/Codex 插件支持

## 适用场景

- 在终端中用多个模型代理并行处理编码与工作流任务
- 通过 codg.toml 配置自定义代理、权限与 MCP 服务
- 在本地 llama.cpp/ollama 模型上运行代理而不调用云端 API
- 通过 Telegram 频道或 Web UI 远程驱动代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: The next easy code and work AI agents harness system, auto and asynchronous, concurrency and high performance, Effic
> L53: - Multi models providers (100+ API and Pro providers, Custom URL API) and local models via by openai-compat or clau
> L66: - Claude Code and Codex Plugin support, and Codg api/sdk/acp/plugin support

## 星数曲线

```mermaid
xychart-beta
    title "vcaesar/codg 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-22", "2026-12-27", "2027-01-01"]
    y-axis "stars" 45 --> 50
    line [46, 47, 48, 49, 49]
```

2026-12-03 46 → 2027-01-01 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8cc560508858` · [字段定义](../../DATASET.md)*
