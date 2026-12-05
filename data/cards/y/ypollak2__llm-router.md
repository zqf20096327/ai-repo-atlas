# ypollak2/llm-router

⭐ 135 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ypollak2/llm-router) · 个人维护

**为 AI 编码工具做免费优先模型路由，降低订阅额度消耗**

以 hook 方式接入 Claude Code、Codex CLI、Cursor、Gemini CLI 等编码工具的生命周期，在宿主模型读取提示词前先拦截，用正则启发式分类，可路由的提示词先由免费/本地模型生成草稿，按需沿回退链上升至付费模型；草稿默认为建议性质，除非启用 zero-Claude 模式。无需 API key 即可在 Claude 订阅下经 MCP 工具与本地模型路由；提供熔断回退、密钥保护路由（仅回环 Ollama）、会话节省统计与本地自审计，定位个人开发者与小团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 拦截提示词，免费/本地模型优先草稿，熔断回退链
- Claude 订阅下无需 API key，经 MCP 工具与本地模型路由
- 含密钥的提示词仅发往回环本地模型或拒绝
- llm-router status 分开报告已验证/未验证节省

## 适用场景

- Claude Pro/Max 订阅下减少低价值问题对五小时额度的占用
- 为多种 AI 编码工具统一配置模型路由策略
- 在含密钥的代码场景中把提示词限定在本地模型处理

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  llm-router hooks into your coding tool's own lifecycle, reads each prompt before the
> L67: Python agents route in-process, no server: `from llm_router import Router; r = Router(budget_usd=0.50).run("...")` 
> L152: |Providers|Free-first — Ollama (local), OpenRouter, Gemini, Groq, your Claude subscription|guide/PROVIDERS.md|

## 星数曲线

```mermaid
xychart-beta
    title "ypollak2/llm-router 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 118 --> 136
    line [120, 119, 123, 126, 127, 129, 130, 131, 133, 134, 135]
```

2026-11-02 120 → 2026-12-05 135（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `05440246908f` · [字段定义](../../DATASET.md)*
