# wyolet/relay

⭐ 32 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/wyolet/relay) · [官网](https://docs.wyolet.com) · 组织维护

**自托管 LLM 网关：为自有 provider key 提供路由、池化与用量核算**

单 Go 二进制实现的自托管 LLM 网关，双监听端口分别提供推理 API 与控制平面（管理 UI、控制 API、Prometheus 指标）。客户端保留 OpenAI/Anthropic SDK 仅改 base URL，两种 wire shape 之间可自动转换；提供 key 池（多策略选取+熔断）、限流、团队/项目租户与 RBAC、OIDC/SCIM、审计日志，以及用量、成本与 payload 记录（可写入 ClickHouse/S3/Postgres/JSONL）。Apache-2.0，不发遥测；但自定义 RBAC 角色需离线许可文件，发布镜像仅 linux/amd64。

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

- OpenAI 与 Anthropic 兼容端点，两种请求 shape 间自动翻译（含 SSE 流式逐事件转换）
- key 池：prioritized/round-robin/LRU 选取、每 key 熔断、401 时后台自愈
- 每请求一条用量/成本记录，记录落地 ClickHouse/Postgres/S3/JSONL
- Helm chart 含 HPA、PDB、ServiceMonitor 及捆绑 Postgres/ClickHouse/Dragonfly

## 适用场景

- 团队共享多把 provider key 并统一限流与成本核算
- 让 OpenAI/Anthropic SDK 与 Claude Code、Codex CLI、OpenCode 改指向自建网关
- 在 Kubernetes 中以 GitOps 方式管理 LLM 接入策略
- 对直连 provider 的调用经 OTLP 上报并纳入统一用量记录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Relay is a single Go binary with two listeners: the inference API on `:8080` and the control plane (admin UI, contr
> L19: **Scope.** Relay is infrastructure: routing, keys, limits and accounting. It does not resell tokens and does not pi

## 星数曲线

```mermaid
xychart-beta
    title "wyolet/relay 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-20 31 → 2026-12-19 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f7746ef6c92` · [字段定义](../../DATASET.md)*
