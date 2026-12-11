# charmbracelet/crush

⭐ 29,323 · Go · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/charmbracelet/crush) · [官网](https://crush.charm.land) · 组织维护

**终端里的 agentic 编程工具，接入自选 LLM 辅助写代码**

Crush 是运行在终端中的 agentic 编程工具，将用户的工具、代码与工作流接入所选 LLM。支持通过 OpenAI 或 Anthropic 兼容 API 配置多种模型，可在会话中切换 LLM 并保留上下文；按项目维护多个会话与上下文，利用 LSP 提供附加上下文，通过 MCP（http/stdio/sse）扩展能力，并支持 MCP 服务器经 Claude Channels 推送实时事件。可在 macOS、Linux、Windows（PowerShell 与 WSL）、Android、FreeBSD 等平台的终端运行。提供 brew、Nix、deb、Scoop、二进制等安装方式，采用 FSL-1.1-MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,156 位贡献者
- 涨星:近 1 天 **+14**(自 20261016 起算)
- 安装:npm 包 `@charmland/crush` 月下载 38,520
- 平台:WINDOWS / MACOS / LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 多模型支持：OpenAI/Anthropic 兼容 API，可接入自定义模型
- 会话中切换 LLM 并保留上下文，多会话/多项目管理
- LSP 增强上下文，MCP（http/stdio/sse）扩展能力
- 覆盖 macOS/Linux/Windows/Android/BSD 等多平台终端

## 适用场景

- 在终端里让 AI 代理辅助完成编码任务
- 在同一项目中维护多个工作会话与上下文
- 通过 MCP 与 hooks 把 CI、webhook 事件接入编程会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Your new coding bestie, now available in your favourite terminal. Your tools, your code, and your workflows, wired 
> L14: - **Multi-Model:** choose from a wide range of LLMs or add your own via OpenAI-
> L19: - **Extensible:** add capabilities via MCPs (`http`, `stdio`, and `sse`)

## 星数曲线

```mermaid
xychart-beta
    title "charmbracelet/crush 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 29035 --> 29349
    line [29061, 29075, 29088, 29095, 29100, 29114, 29125, 29138, 29153, 29157, 29165, 29176, 29199, 29213, 29218, 29219, 29228, 29246, 29266, 29267, 29275, 29276, 29287, 29296, 29323, 29323]
```

2026-11-12 29,061 → 2026-12-11 29,323（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a09b5c5fad4a` · [字段定义](../../DATASET.md)*
