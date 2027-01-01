# ncsa/lumen

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ncsa/lumen) · 组织维护

**给机构管理模型访问与用量额度的自托管 AI 网关**

自托管的 AI 网关：提供网页聊天界面与 OpenAI 兼容 API 代理，管理员可配置多个模型端点、轮询负载均衡并跳过不健康后端。内置基于所有权的模型访问控制、按用户/组的 token 预算（coin 池）、通过 CILogon 的机构身份登录、机器对机器的 Projects 账户，以及用户/组/用量分析管理面板。还提供 Anthropic Messages API 子集、Prometheus 指标、速率限制（可接 Redis 多 worker 部署）。部署依赖 Docker Compose 与公网域名（OAuth 需要），数据库迁移仅支持 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 代理，支持 OpenAI 兼容端点、Ollama、vLLM 等后端
- 所有权式模型访问控制与一次性使用确认机制
- 按用户/组的 coin 预算与基于 CILogon 属性的组自动分配规则
- 多端点 round-robin 负载均衡与 Prometheus 指标端点

## 适用场景

- 为研究机构搭建统一的模型接入网关并控制预算
- 为内部工具提供可配额、可审计的 OpenAI 兼容 API 端点
- 按身份属性自动分组并管理成员的模型使用额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lumen is a self-hosted AI gateway. It provides a web chat interface and an OpenAI-compatible API proxy, while giving
> L7: - OpenAI-compatible API proxy — use Lumen as a drop-in endpoint from any tool or script
> L13: - Token budgets per user and group — with optional auto-refresh

## 星数曲线

```mermaid
xychart-beta
    title "ncsa/lumen 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-17", "2027-01-01"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-02 11 → 2027-01-01 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ffc41c3c903d` · [字段定义](../../DATASET.md)*
