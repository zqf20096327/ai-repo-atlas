# yufanwang07/provenance-core

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yufanwang07/provenance-core) · 个人维护

**把多家免费 LLM 额度聚合为一个兼容端点的路由网关**

本地运行的 LLM 网关：将 google、groq、openrouter、kilo、cloudflare、nvidia 等十余家提供商的免费额度汇聚到同一个 OpenAI、Anthropic 与 Responses 兼容的 API 端点（默认 127.0.0.1:4141）。核心机制是按强度给模型打分并分为 ember/spark/solstice/nova 四个层级，请求按层级路由，模型触顶时在同层内故障转移，并保持会话粘在同一模型上。自带 tiers/calibrate 命令查看与测量可用容量，无 key 也可通过 Kilo 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合十余家提供商免费额度，暴露 OpenAI/Anthropic/Responses 兼容端点
- 按强度分四层（ember/spark/solstice/nova）路由，触顶自动同层故障转移
- 会话粘滞保持同一模型
- tiers 与 calibrate 命令查看/测量容量

## 适用场景

- 让 Claude Code/Codex 等客户端使用聚合的免费 LLM 额度
- 用统一的层级名代替挑选具体模型
- 管理多家免费 key 的容量与故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  free llm capacity, pooled behind one endpoint
> L11:  a dozen providers' free tiers (google, groq, openrouter, kilo, cloudflare, nvidia, …) served as one openai-, anthr

## 星数曲线

```mermaid
xychart-beta
    title "yufanwang07/provenance-core 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `082dfc3939da` · [字段定义](../../DATASET.md)*
