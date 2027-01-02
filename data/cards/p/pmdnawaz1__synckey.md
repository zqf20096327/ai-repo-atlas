# pmdnawaz1/synckey

⭐ 12 · Python · 推送 2027-01-01 · [GitHub](https://github.com/pmdnawaz1/synckey) · [官网](https://pmdnawaz1.github.io/synckey/) · 个人维护

**开发者：一个 API key 统一接入 15 家 LLM 提供商的网关**

本地运行的 LLM 网关，以单个 OpenAI 兼容端点对外提供服务，后端接入 15 个内置提供商并可注册自定义 OpenAI 兼容端点。核心机制：多 key 轮换与冷却、跨提供商自动故障转移、按质量层级的模型降级（tier fallback）、延迟队列（X-Synckey-Defer 头 + result_url 轮询）、批量任务、按应用签发的子 key 与日/月预算限制、路由策略（priority/latency/reliability/cost）、TUI 实时仪表盘。状态存于 SQLite；需 Python 3.10+ 与至少一个提供商 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点 + 15 个内置提供商与自定义端点注册
- 多 key 冷却与自动故障转移、tier fallback 质量下限机制
- 延迟请求队列与批量任务，结果落盘 SQLite 可轮询
- 应用级子 key、日/月预算软限制与 CLI/TUI 管理工具

## 适用场景

- 团队共享一个网关，为各应用分配独立 key 与花费限额
- 多家免费/付费 key 混用时自动切换，避免限流中断任务
- 客户端不便阻塞时提交请求后轮询取回结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **synckey** lets your app use Gemini, Groq, OpenAI, Anthropic, Cerebras, Mistral, DeepSeek, xAI, and more — through
> L126: The 15 built-in providers are **Gemini, Groq, Cerebras, NVIDIA NIM, GitHub Models, Cohere, OpenRouter, Together AI
> L135: You can also register a custom OpenAI-compatible endpoint in `~/.synckey/config.toml`.

## 星数曲线

```mermaid
xychart-beta
    title "pmdnawaz1/synckey 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-26 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2f80b000d480` · [字段定义](../../DATASET.md)*
