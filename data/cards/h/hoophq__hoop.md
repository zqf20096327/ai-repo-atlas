# hoophq/hoop

⭐ 893 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hoophq/hoop) · [官网](https://hoop.dev) · 组织维护

**给 AI agent 加 sidecar 代理：运行时脱敏并拦截危险命令**

以单个二进制 sidecar 形式部署在 agent 与数据库/API 之间：agent 只需把连接指向本地端口即可生效，无需改 SDK 或提示词。四大控制：响应内存中改写敏感字段的数据脱敏（可选 ONNX 模型识别姓名/机构）、拦截破坏性语句的 guardrail 拒绝列表、执行前由 agent 评估动作风险的 Session Analyzer、需人工一次性审批的 Reviews。支持 postgres/mysql/http/grpc/mcp 等协议，可经 Helm 部署到 Kubernetes，可选控制面管理 sidecar 集群。无许可时限制为一条 guardrail 与一条脱敏规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改一行端口接入：请求不改动，响应在内存中脱敏
- 破坏性语句在到达数据库前被拦截并返回自定义错误
- 本地规则优先的风险评估 Session Analyzer，减少模型调用
- 支持 12 种协议，WASM 插件可扩展新协议

## 适用场景

- 让 AI agent 查询生产数据库时自动隐藏敏感字段
- 阻止 agent 执行 DELETE/DROP 等破坏性 SQL
- 对高风险操作引入人工审批流程
- 在 Kubernetes 中按上游资源统一部署防护 sidecar

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: Runtime control for agents
> L75: - **Sidecar.** One binary (`hoop start sidecar`) next to each resource. Each listener decodes one wire protocol and
> L98: **Session Analyzer.** An agent scores every action's intent and syntax for risk before it executes. Local rules run

## 星数曲线

```mermaid
xychart-beta
    title "hoophq/hoop 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 862 --> 895
    line [864, 867, 869, 870, 872, 873, 875, 874, 873, 877, 879, 883, 884, 886, 887, 891, 892, 893, 893]
```

2026-11-25 864 → 2026-12-24 893（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7e75c0a77126` · [字段定义](../../DATASET.md)*
