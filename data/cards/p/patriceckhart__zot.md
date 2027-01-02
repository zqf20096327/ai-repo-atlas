# patriceckhart/zot

⭐ 384 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/patriceckhart/zot) · [官网](https://zot.sh) · 个人维护

**Go 编写的轻量 coding agent 运行外壳，支持 30+ 模型供应商**

以单个静态二进制分发的终端编码 agent 工具：内置读写/编辑/bash/glob 等工具，三种运行模式（TUI、print、json），内置 Telegram bot。接入 30+ 模型供应商，支持 API key 与订阅 OAuth 登录、token 自动刷新。运行状态可持久化，`zot continuous run` 提供崩溃可恢复的持续运行，后端可选本地 journal、SQLite 或外部 PostgreSQL。扩展经 subprocess + JSON-RPC 以任意语言接入，默认不安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，支持 Linux/macOS/Windows 的 amd64 与 arm64
- 内置 30+ 供应商与本地模型（Ollama）接入，多路径凭证查找与自动 token 刷新
- 崩溃可恢复的持续运行（continuous run/serve/attach），审批与预算持久化
- AGENTS.md 常驻指令与 SKILL.md 可复用指令机制

## 适用场景

- 在终端里用 CLI/TUI 方式运行编码 agent
- 通过 Telegram bot 远程驱动编码任务
- 需要长时间运行且崩溃后可恢复的 agent 任务
- 管理多个模型供应商的 API key 与订阅登录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Yet another coding agent harness, lightweight and written (vibe-slopped) in go.
> L16: - built-in providers for Anthropic, OpenAI/Codex/Responses, Kimi, DeepSeek, Google Gemini/Vertex, GitHub Copilot, B
> L25: - durable, crash-recoverable runs in a persistent local store via `zot continuous run`, or hosted for multiple clie

## 星数曲线

```mermaid
xychart-beta
    title "patriceckhart/zot 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 373 --> 383
    line [374, 377, 378, 379, 381, 382, 382]
```

2026-12-03 374 → 2027-01-02 382（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6dd4391bf969` · [字段定义](../../DATASET.md)*
