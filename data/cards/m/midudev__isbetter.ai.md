# midudev/isbetter.ai

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/midudev/isbetter.ai) · [官网](https://isbetter.ai) · 个人维护

**在同一提示词下盲测对比多个 AI 模型的输出、速度与成本**

一个模型对比平台：让两个匿名模型回答同一提示词，用户盲选更优结果后揭示来源，投票汇总为 Bradley–Terry 公共排行榜，附速度、token 与成本数据。自带 Playground，支持同时向最多 6 个模型发起同一提示并流式查看结果，可提取代码并在沙箱中实时预览。密钥保存在浏览器 localStorage，不经过其服务器。基于 Astro + Cloudflare Workers/D1/R2 构建，投票需 Google 登录，完整榜单与对决功能需本地配置 D1/R2 及 OAuth 凭据。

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

- 盲测对决：匿名双模型同题作答，投票后揭示来源
- Playground 同一提示最多对 6 个模型流式对比，含首 token 时间、生成速度、成本指标
- 支持 12 类接入渠道，含任何 OpenAI 兼容本地服务器（Ollama、LM Studio、llama.cpp）
- 密钥仅存浏览器 localStorage，服务器不经手 API key

## 适用场景

- 盲选判断哪个模型的输出更适合我的任务
- 对比各模型的生成速度、token 用量与成本
- 在本地通过 OpenAI 兼容服务器对比自托管模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: - **Playground** — the original bring-your-own-keys arena at `/playground`:
> L26: ## Supported providers
> L66: - Streaming responses over SSE with a per-provider registry (`src/scripts/providers/`)

## 星数曲线

```mermaid
xychart-beta
    title "midudev/isbetter.ai 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-30"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-12-01 62 → 2026-12-30 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `10092b09ee6b` · [字段定义](../../DATASET.md)*
