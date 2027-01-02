# lenadweb/stream-deck-ai-limits

⭐ 35 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lenadweb/stream-deck-ai-limits) · [官网](https://marketplace.elgato.com/product/ai-usage-limits-b78ef6c4-0165-4bf2-8ba8-889f723e915f) · 个人维护

**在 Stream Deck 键/旋钮上监控 9 家 AI 编码服务的用量与重置时间**

一款 Elgato Stream Deck 插件，将 Claude、Codex、CodeRabbit、Antigravity、Gemini CLI、MiniMax、Ollama Cloud、OpenCode、OpenRouter 的配额余量与重置倒计时渲染到按键与旋钮上，支持条形/环形布局与绿黄红配色。Claude、Codex、CodeRabbit、Gemini CLI、Antigravity 复用各自 CLI 的登录凭据，其余四家需填 API key；用量每 15 分钟缓存刷新，同 provider 多按键共享一次请求。另有可选 CodexBar 本地后端用于无原生 action 的 provider。安装来自 Elgato Marketplace 或 GitHub Releases，需 Stream Deck 7.1+ 与 macOS 12+/Windows 10+。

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

- 9 个 AI 编码服务各有一个原生 action，覆盖按键与 Stream Deck+ 旋钮
- 五个 provider 复用自身 CLI 登录凭据，无需复制 token
- 用量缓存并每 15 分钟刷新，同 provider 磁贴共享请求
- 可选 CodexBar 本地 JSON API 后端，仅连接 127.0.0.1

## 适用场景

- 在 Stream Deck 按键上一眼查看各家 AI 编码配额剩余
- 通过颜色与倒计时掌握配额重置时间，减少打开计费页面
- 长按按键打开对应 CLI、用量页面或启动命令

## 场景标签

 · 领域:开发者工具/硬件外设插件

## 证据(README 行号)

> L7: Track usage limits and reset times for **Claude**, **Codex**, **CodeRabbit**, **Antigravity**, **Gemini CLI**, **Min
> L18: - **One action per provider:** focused native actions for nine AI coding services, plus an optional CodexBar backen
> L154: The plugin is a thin rendering layer: it asks `@lenadweb/ai-limits` for a normalized usage summary per provider, t

## 星数曲线

```mermaid
xychart-beta
    title "lenadweb/stream-deck-ai-limits 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-12-18 32 → 2027-01-02 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f23e951add6` · [字段定义](../../DATASET.md)*
