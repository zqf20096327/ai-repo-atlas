# thediymaker/obleth-gateway

⭐ 34 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/thediymaker/obleth-gateway) · [官网](https://obleth.com) · 个人维护

**多租户 AI 网关：为共享 GPU 集群做加权公平调度**

用 Rust 编写的多租户 AI 网关，部署在负载均衡器与上游后端之间，为共享 GPU 基础设施（大学集群、本地部署、云）提供身份、加权公平准入、自动模型选择、健康验证与成本/能耗/计费核算。兼容任何 OpenAI 后端，在 HPC 上以 Slurm 作业启动模型，在 Kubernetes 上按就绪副本调整池大小。数据面仅依赖 Redis 与进程内缓存，Postgres/ClickHouse 故障只降级核算不影响请求服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型池的加权公平队列调度，组→租户→密钥分层分配容量
- model:"auto" 自动模型选择，含能力过滤与对话粘性
- Verdicts 端点用单 token 概率分布输出结构化判定
- Slurm/Kubernetes 部署管理，遥测 WAL 断电续传

## 适用场景

- 大学/机构共享 GPU 集群上多团队公平使用模型
- 统一一个端点接入自托管与云端 OpenAI 兼容后端
- 为多租户 AI 服务做配额、预算与计费核算
- Claude Code 等客户端指向自有模型只需改 base URL

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **obleth is a multi-tenant AI gateway for shared GPU infrastructure — university clusters, on-prem deployments, and 
> L12: Point your clients at obleth and register your models. The gateway adds identity, weighted fairshare admission, aut

## 星数曲线

```mermaid
xychart-beta
    title "thediymaker/obleth-gateway 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-10", "2026-12-17", "2026-12-23"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 33, 34, 34]
```

2026-11-24 30 → 2026-12-23 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `558f0f3b4b5f` · [字段定义](../../DATASET.md)*
