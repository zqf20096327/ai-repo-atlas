# midudev/isbetter.ai

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/midudev/isbetter.ai) · [官网](https://isbetter.ai) · 个人维护

**多模型盲测对比平台：同 prompt 流式出答案、测速度成本**

一个让用户对 AI 模型做盲选对比的 Web 应用：同一个 prompt 发给多个模型，答案流式展示并附沙箱实时代码预览，支持隐藏模型身份投票并生成 Bradley–Terry 排行榜，记录速度、token 数与成本。提供两种使用路径：线上盲决斗（Google 登录投票），以及自带 API key 的 Playground（最多 6 模型同赛、key 存浏览器 localStorage）。技术栈为 Astro + Cloudflare Workers + D1/R2，需 Node ≥24 与 Bun。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 prompt 并发对比最多 6 个模型，SSE 流式输出
- 三种结果视图：原始输出、抽取代码、沙箱实时预览
- 盲选投票 + Bradley–Terry 排行榜（含 95% 区间、速度与成本指标）
- API key 仅存浏览器 localStorage，不经服务器

## 适用场景

- 用同一 prompt 对比多个模型谁答得更好
- 按速度与成本挑选适合的模型
- 分享一场模型对战链接给他人查看结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L26: ## Supported providers
> L12: - **Leaderboard** — Bradley–Terry scores with 95% intervals, per category, next to measured speed and cost per run 
> L61: - Astro with server routes on Cloudflare Workers

## 星数曲线

```mermaid
xychart-beta
    title "midudev/isbetter.ai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2026-12-19", "2027-01-02"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-12-04 62 → 2027-01-02 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `54807913e351` · [字段定义](../../DATASET.md)*
