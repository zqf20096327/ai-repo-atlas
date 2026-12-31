# kabudu/token-scavenger

⭐ 15 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/kabudu/token-scavenger) · [官网](https://kabudu.github.io/token-scavenger/) · 个人维护

**自托管 LLM 路由器：优先 scavenging 本地与免费额度 token**

用 Rust 编写的单二进制、自托管 OpenAI 兼容 LLM 路由器：用户只需修改 OpenAI SDK 的 base_url，由它接管 provider 凭据、路由逻辑、模型发现、熔断重试、用量统计与内嵌管理面板。内置 19 个 provider 与自动模型发现，支持免费额度优先路由与可配置付费回退，提供项目级 API key、预算控制、Prometheus 指标与 SQLite 持久化。通过 Homebrew、预编译二进制或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（chat completions/SSE、embeddings、/v1/models），改动 base_url 即接入
- 19 个内置 provider，免费额度优先路由与可配置回退链
- 熔断器、健康检查、重试、Prometheus 指标与内嵌 Web 仪表盘
- 项目级 API key、预算与隐私策略；SQLite 持久化

## 适用场景

- 聚合多个免费额度 API 并自动优先使用它们
- 为多个应用分发带预算与权限的项目 API key
- 混合本地模型与云上免费/付费模型并自动路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **A lightweight, single-binary, self-hosted OpenAI-compatible LLM router that intelligently scavenges local and free
> L33: - **Full OpenAI-compatible API** (chat completions + streaming SSE, embeddings, `/v1/models`)
> L34: - **19 built-in providers** with automatic model discovery, including local OpenAI-compatible upstreams

## 星数曲线

```mermaid
xychart-beta
    title "kabudu/token-scavenger 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4318d9551fc4` · [字段定义](../../DATASET.md)*
