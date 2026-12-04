# prominence-chan/provenance-core

⭐ 3 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/prominence-chan/provenance-core) · 个人维护

**把多家免费 LLM 额度汇入一个 OpenAI/Anthropic 兼容端点**

本地运行的 LLM 网关：聚合 google、groq、openrouter、kilo、cloudflare、nvidia 等十余家提供商的免费额度，暴露一个兼容 OpenAI、Anthropic 与 Responses 格式的 API。每个模型打分归入四个强度分层，请求锁定在所属层内，命中限额时在同层故障转移，并保持会话粘在同一模型。附带 tiers 查看与 calibrate 测量命令，Kilo 通道无需 key 即可使用。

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

- 按强度分层的路由：请求锁定层级、同层故障转移
- 会话粘性：对话保持在同一模型上
- 兼容 OpenAI / Anthropic / Responses 三种 API 格式
- 无 key 可经 Kilo 使用；导出各家 key 扩容

## 适用场景

- 为 Claude Code 或 Codex 配置一个免费模型后端
- 聚合散落各家的免费额度统一调用
- 用分层名称而非具体模型名选模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  free llm capacity, pooled behind one endpoint
> L11:  a dozen providers' free tiers (google, groq, openrouter, kilo, cloudflare, nvidia, …) served as one openai-, anthr

## 星数曲线

```mermaid
xychart-beta
    title "prominence-chan/provenance-core 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `309fbdc4e2c2` · [字段定义](../../DATASET.md)*
