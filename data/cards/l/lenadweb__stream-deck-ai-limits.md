# lenadweb/stream-deck-ai-limits

⭐ 32 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lenadweb/stream-deck-ai-limits) · [官网](https://marketplace.elgato.com/product/ai-usage-limits-b78ef6c4-0165-4bf2-8ba8-889f723e915f) · 个人维护

**在 Stream Deck 按键上显示九家 AI 编码服务的用量与重置时间**

一款 Stream Deck 插件，为 Claude、Codex、CodeRabbit、Antigravity、Gemini CLI、MiniMax、Ollama Cloud、OpenCode、OpenRouter 各提供一个独立 action，在按键与拨盘上渲染用量条、环形仪表与重置倒计时。Claude、Codex 等五家直接读取其 CLI 已登录的凭据文件，其余四家需填 API key；用量缓存并每 15 分钟刷新，同 provider 的多块按键共享请求。另提供可选 CodexBar 本地后端 action。需 Stream Deck 7.1+ 与 macOS 12+/Windows 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 provider 各自独立 action，支持按键与 Stream Deck+ 拨盘
- Claude/Codex/Gemini CLI 等自动复用其 CLI 登录凭据，无需手动填 token
- 每 15 分钟后台刷新，同 provider 的多个按键共享一次请求
- 可选 CodexBar 本地 JSON API 后端，仅连接 127.0.0.1

## 适用场景

- 在 Stream Deck 按键上随时查看各 AI 编码服务的剩余额度与重置时间
- 管理多个 AI 编码订阅，避免逐个打开终端或账单页查看用量
- 为不同账号或额度窗口排布一排用量监控按键

## 场景标签

 · 领域:开发者工具/AI 服务用量监控

## 证据(README 行号)

> L7: Track usage limits and reset times for **Claude**, **Codex**, **CodeRabbit**, **Antigravity**, **Gemini CLI**, **Min
> L18: - **One action per provider:** focused native actions for nine AI coding services, plus an optional CodexBar backen
> L154: The plugin is a thin rendering layer: it asks `@lenadweb/ai-limits` for a normalized usage summary per provider, t

## 星数曲线

```mermaid
xychart-beta
    title "lenadweb/stream-deck-ai-limits 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-18 32 → 2026-12-19 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8bd7be05d6b7` · [字段定义](../../DATASET.md)*
