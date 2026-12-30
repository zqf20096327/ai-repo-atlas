# DevDock-AI/claude-unlimited

⭐ 443 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DevDock-AI/claude-unlimited) · [官网](https://github.com/DevDock-AI/claude-unlimited#readme) · 个人维护

**Claude Code CLI 订阅/API 密钥池化轮换工具**

本地运行的代理与仪表盘：将 Claude Pro/Max/Ultra、ChatGPT/Codex、Grok 订阅及 Anthropic/Gemini API 密钥汇成供应池，接入 Claude Code CLI；账户达到用量上限后在请求间自动切换，无需中断会话。通过将其他模型响应转换为 Anthropic API 形状实现路由，带用量统计、成本追踪、HUD 与活动日志。凭据存于系统密钥环，100% 本地无云端组件。macOS 测试最充分，Windows/Linux 为尽力支持。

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

- 多订阅与 API 密钥混合池化，达到限额后在请求间自动切换
- Codex/Grok/Gemini 账户响应转换为 Anthropic API 形状，Claude Code 无感知
- 100% 本地：无遥测、无云端组件，凭据存 OS 密钥环
- 本地仪表盘：实时用量、成本追踪、按项目归属与活动日志

## 适用场景

- 多个 Claude 订阅轮换，避免会话因用量限额中断
- 在 Claude Code 中使用 ChatGPT/Codex 账户的额度
- 本地仪表盘查看各账户用量与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: Anthropic and Gemini API keys, into one continuous supply for Claude Code. When an account runs dry, the next one ta
> L60: ||**Claude Code, powered by GPT** — a Codex account is translated to and from the Anthropic API shape, with real to
> L89: **The rotation is invisible to Claude Code.** It sends one request, gets one answer. It is
> L99: - **No account. No sign-up. No cloud component.** There is no Claude Unlimited server. It

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/claude-unlimited 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 357 --> 450
    line [364, 366, 368, 378, 380, 383, 386, 388, 390, 394, 397, 400, 407, 406, 411, 413, 414, 416, 420, 424, 428, 432, 443]
```

2026-12-01 364 → 2026-12-30 443（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4682d1ae8b75` · [字段定义](../../DATASET.md)*
