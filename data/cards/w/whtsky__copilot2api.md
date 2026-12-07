# whtsky/copilot2api

⭐ 40 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/whtsky/copilot2api) · 个人维护

**把 GitHub Copilot 转成 OpenAI/Anthropic 等兼容 API 的本地代理**

用 Go 编写的轻量代理，通过 GitHub Device Flow OAuth 登录并自动刷新 Copilot 令牌，将 Copilot API 以 OpenAI、Anthropic、Gemini、AmpCode 四种兼容端点形式暴露，支持流式 SSE、embeddings、模型路由与用量查询。面向已有 GitHub Copilot 订阅、希望在其他工具与 SDK 中复用该订阅的开发者。README 明确说明该代理仅供本地开发使用，不实现 API key 校验，不应公开暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Gemini/AmpCode 四类兼容 API 端点
- GitHub Device Flow 登录与令牌自动刷新
- 内置 codex-auto-review 模型路由与自定义精确匹配路由
- 仅限本地使用，无 API key 校验

## 适用场景

- 让 Claude Code/Codex/Gemini CLI 走本地代理调用 Copilot
- 用 OpenAI/Anthropic Python SDK 直接请求 Copilot 模型
- 本地开发环境中统一多个编码工具的后端地址

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight Go proxy that exposes GitHub Copilot as OpenAI-compatible, Anthropic-compatible, Gemini-compatible, an
> L225: 1. Authenticates with GitHub via Device Flow OAuth

## 星数曲线

```mermaid
xychart-beta
    title "whtsky/copilot2api 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 35 --> 41
    line [37, 36, 37, 38, 39, 40, 40]
```

2026-11-07 37 → 2026-12-07 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f2815ba56013` · [字段定义](../../DATASET.md)*
