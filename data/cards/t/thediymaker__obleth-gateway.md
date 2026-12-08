# thediymaker/obleth-gateway

⭐ 32 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/thediymaker/obleth-gateway) · [官网](https://obleth.com) · 个人维护

**面向共享 GPU 基础设施的多租户 AI 网关**

以 Rust 编写的 AI 网关，部署在负载均衡器与上游后端（OpenAI 兼容 API 或本地托管服务）之间，为多租户场景提供身份、加权公平准入、自动模型选择、健康探测与成本/能耗/计费核算。支持 Chat、embeddings、rerank、语音、图像/视频生成、Anthropic Messages API 与 MCP 服务器等端点；在 HPC 集群上以 Slurm 作业方式启动模型，在 Kubernetes 上按就绪副本调整池大小。数据面仅依赖 Redis 与进程内缓存，Postgres/ClickHouse 故障不影响请求服务。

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

- 加权公平排队调度：组→租户→密钥逐层按权重分配，多副本经 Redis 实现集群级限额
- model: auto 自动选模型：按能力过滤、容量/成本/匹配度打分，可选分类模型判断难度
- 模型增益（boons）：为缺少能力的模型补 vision、结构化输出、工具循环、投机解码、RAG 等
- Verdicts 端点：单 token 调用输出带概率分布的布尔/选项/评分型结构化判定

## 适用场景

- 大学集群/本地部署中多个租户共享 GPU 跑模型
- 客户端不改 SDK 只换 base URL 即接入 OpenAI 与 Anthropic 后端
- 让 Claude Code 指向自托管模型使用 Anthropic Messages API
- 以结构化 verdict 替代解析生成文本做业务判定

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **obleth is a multi-tenant AI gateway for shared GPU infrastructure — university clusters, on-prem deployments, and 
> L12: Point your clients at obleth and register your models. The gateway adds identity, weighted fairshare admission, aut
> L5: License: BSL 1.1

## 星数曲线

```mermaid
xychart-beta
    title "thediymaker/obleth-gateway 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-26", "2026-11-30", "2026-12-08"]
    y-axis "stars" 24 --> 33
    line [25, 26, 27, 30, 31, 32, 32]
```

2026-11-08 25 → 2026-12-08 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c3c6c82392a4` · [字段定义](../../DATASET.md)*
