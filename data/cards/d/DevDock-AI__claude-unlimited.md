# DevDock-AI/claude-unlimited

⭐ 443 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DevDock-AI/claude-unlimited) · [官网](https://github.com/DevDock-AI/claude-unlimited#readme) · 组织维护

**在 Claude Code 内轮换多个订阅与 API key 的本地代理仪表盘**

本地运行的代理与账户池工具：将 Claude Pro/Max/Ultra、ChatGPT/Codex、Grok 订阅及 Anthropic/Gemini API key 汇成一个池，在请求间隙自动切换账户，使 Claude Code 会话不中断。请求被翻译为 Anthropic API 形状，支持模型映射、按模型限额、用量统计与成本追踪仪表盘。凭据存于 OS keystore，无遥测与云组件；安装脚本要求 Python 3.10+、git 与 claude CLI，主要在 macOS 上开发测试，Windows/Linux 为尽力支持。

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

- 订阅与 API key 混合池，请求间无缝轮换，会话上下文不变
- Codex/Grok/Gemini 账户被翻译为 Anthropic API 形状，含流式输出
- 本地仪表盘：用量条、成本追踪、按项目归属、活动日志
- 凭据存于 Keychain/Secret Service/DPAPI，支持加密导出导入

## 适用场景

- 多账户轮换避免 Claude Code 会话因用量上限中断
- 用 ChatGPT/Codex 或 Grok 订阅驱动 Claude Code
- 本地追踪各账户、各项目的 token 消耗与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Claude Unlimited pools your Claude (Pro · Max · Ultra), ChatGPT/Codex and Grok subscriptions, plus
> L58: |🔄|**Seamless rotation** — the handover happens between requests. Your session never breaks, never prompts, never r
> L83:    claude  (or any Anthropic-API client)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d846326f8713` · [字段定义](../../DATASET.md)*
