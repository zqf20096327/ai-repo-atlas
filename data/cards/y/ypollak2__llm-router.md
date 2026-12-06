# ypollak2/llm-router

⭐ 135 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ypollak2/llm-router) · 个人维护

**为 AI 编码工具做免费模型优先路由的本地 LLM 路由器**

以钩子方式接入 Claude Code 等 AI 编码工具，在提示词送达模型前先行拦截：先用正则启发式分类，可路由的提示词交由免费或本地模型起草，必要时沿链路上探到付费模型。通过 MCP 工具与本地模型运行，Claude 订阅下无需 API key；草稿默认仅为建议性输出。提供熔断降级、密钥内容仅走本地回环 Ollama 的安全策略、会话成本摘要与本地路由 RAM 配置表。面向 Claude Pro/Max 订阅的个人开发者与小团队。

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

- 拦截提示词→免费/本地模型优先起草→按需上探付费模型的回退链
- 含密钥的请求仅发送至本地回环 Ollama 或直接拒绝
- 13 类编码工具宿主一键安装（llm-router install --host）
- 熔断器跳过失败/限流提供方，状态与节省量分类为 verified/unverified

## 适用场景

- 订阅额度被简单问题消耗时把低价值提示词路由到免费模型
- 在无 API key 的订阅环境中接入本地与免费模型池
- 涉及密钥的提示词强制走本地模型
- 查看按提供方、延迟分位数拆分的成本与路由统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  llm-router hooks into your coding tool's own lifecycle, reads each prompt before the
> L67: Python agents route in-process, no server: `from llm_router import Router; r = Router(budget_usd=0.50).run("...")` 
> L167: |Providers|Free-first — Ollama (local), OpenRouter, Gemini, Groq, your Claude subscription|guide/PROVIDERS.md|

## 星数曲线

```mermaid
xychart-beta
    title "ypollak2/llm-router 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 118 --> 136
    line [119, 123, 126, 127, 129, 130, 131, 133, 134, 135, 135]
```

2026-11-06 119 → 2026-12-06 135（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5eb6acf0bc3a` · [字段定义](../../DATASET.md)*
