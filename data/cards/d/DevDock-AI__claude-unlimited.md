# DevDock-AI/claude-unlimited

⭐ 454 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DevDock-AI/claude-unlimited) · [官网](https://github.com/DevDock-AI/claude-unlimited#readme) · 组织维护

**本地仪表盘为 Claude Code 轮换多账号订阅与 API key，额度用完自动切换**

以本地代理形式运行的工具：把 Claude（Pro/Max/Ultra）、ChatGPT/Codex、Grok 订阅及 Anthropic、Gemini 等 API key 汇入一个池，在请求间隙自动切换到下一账号，Claude Code 会话不中断、上下文保留。请求被转换为 Anthropic API 形状，含流式输出与模型映射设置；提供本地仪表盘展示用量、费用与活动日志，凭据存于系统密钥库。源码声明 100% 本地运行、无遥测。开发者主要在 macOS 上开发测试，Windows/Linux 为尽力支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 账号在请求间自动轮换，会话与上下文保持不中断
- 将 Codex/Grok/Gemini 账号翻译为 Anthropic API 形状，含 token 级流式
- 本地仪表盘：用量条、费用追踪、按项目归属与活动日志
- 凭据存于系统密钥库，导出支持加密

## 适用场景

- 多个 Claude/GPT 订阅账号轮着用，避免单一账号限额中断会话
- 在 Claude Code 中通过 GPT/Grok 账号继续开发会话
- 本地追踪多账号用量与费用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: Anthropic and Gemini API keys, into one continuous supply for Claude Code. When an account runs dry, the next one ta
> L72: |🔒|**100% local** — no account, no telemetry, no cloud. Your credentials never leave your machine.|
> L83:    claude  (or any Anthropic-API client)

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/claude-unlimited 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 358 --> 462
    line [366, 368, 378, 380, 383, 386, 388, 390, 394, 397, 400, 407, 406, 411, 413, 414, 416, 420, 424, 428, 432, 443, 451, 454]
```

2026-12-03 366 → 2027-01-01 454（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `cf97a0055e0a` · [字段定义](../../DATASET.md)*
