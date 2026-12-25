# wyolet/relay

⭐ 32 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wyolet/relay) · [官网](https://docs.wyolet.com) · 个人维护

**自托管 LLM 网关路由器：统一端点管理自有 provider 密钥**

单 Go 二进制实现的自托管 LLM 网关：对外提供 OpenAI/Anthropic 兼容端点，客户端只需改 base URL。请求流程为鉴权 relay key、套用策略、预留限流容量、从密钥池选取健康主机密钥并流式返回。功能涵盖密钥池化（含断路器与故障转移）、多种限流策略、RBAC/SSO/SCIM、用量与成本记录（ClickHouse/Postgres/JSONL/S3）、Prometheus 指标与 GitOps 管理。Apache-2.0，不发遥测；镜像仅 linux/amd64，自定义 RBAC 角色需许可文件。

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

- OpenAI 与 Anthropic 请求形态互译，形状一致时字节直通
- 密钥池化：prioritized/round-robin/LRU 选取、每密钥断路器、401 后自愈
- 限流支持 requests/concurrency/tokens 及单 token 类别，五种策略
- 单二进制两个监听：推理 API :8080 与控制面 :8081（管理 UI、Prometheus 指标）

## 适用场景

- 自托管环境中用自己的 provider 密钥统一转发 LLM 流量
- 为团队提供密钥池、限流与按请求成本核算
- 通过 Helm 在 Kubernetes 中部署多副本推理网关
- 为 Claude Code/Codex CLI 等客户端改接统一网关端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted LLM gateway: one OpenAI- and Anthropic-compatible endpoint in front of your provider keys, with key poo
> L17: Relay is a single Go binary with two listeners: the inference API on `:8080` and the control plane (admin UI, contr
> L19: **Scope.** Relay is infrastructure: routing, keys, limits and accounting. It does not resell tokens and does not pi

## 星数曲线

```mermaid
xychart-beta
    title "wyolet/relay 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-26 31 → 2026-12-25 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a55559488295` · [字段定义](../../DATASET.md)*
