# timchosen/freeaitokens

⭐ 5 · HTML · MIT · 推送 2026-11-30 · [GitHub](https://github.com/timchosen/freeaitokens) · [官网](https://freeaitokens.co) · 个人维护

**把各家 AI 免费额度汇成一个本地端点，供编程工具调用的路由网关**

通过 npx 运行的本地 API 网关与桌面托盘应用：将多家 AI 提供商的免费额度聚合到一个 OpenAI 兼容端点（127.0.0.1:4949），按请求选择可用模型，遇到限流自动切换到下一家。支持五种 API 格式（OpenAI、Anthropic、Gemini、Ollama 等）及 embeddings、图像、语音、转录、视频等路由。密钥存入系统 keychain；提供商清单由签名列表每 6 小时自动更新。仅本机监听，需本地 token 验证。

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

- 聚合多家提供商免费额度，按请求选模型并在限流时自动故障转移
- 单端点兼容五种 API 格式，覆盖 chat/embeddings/图像/语音/转录/视频路由
- 为 Claude Code、Codex、OpenCode 等工具提供一键启动器，不改写工具配置
- 提供商清单带签名校验自动更新，可回退到内置列表

## 适用场景

- 让 Claude Code / Codex 等编码代理用上各家的免费额度
- 为多个 AI 客户端和编辑器提供统一本地端点
- 脚本和应用中用一个地址调用多家免费模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Up to about **7 billion free AI tokens a month**. AI providers each give a small free allowance; freeaitokens adds m
> L50: - **Speaks five formats**: OpenAI chat completions, Anthropic Messages (Claude Code), OpenAI Responses (Codex), Gem

## 星数曲线

```mermaid
xychart-beta
    title "timchosen/freeaitokens 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-09 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b12b933d2330` · [字段定义](../../DATASET.md)*
