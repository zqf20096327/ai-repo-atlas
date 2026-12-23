# hoophq/hoop

⭐ 893 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hoophq/hoop) · [官网](https://hoop.dev) · 组织维护

**AI 代理的运行时安全旁路：屏蔽敏感数据并拦截破坏性命令**

开源 sidecar（单二进制、单配置文件、MIT），部署在 AI 代理与数据库/API 之间，代理只需改连接端口即可接入，无需 SDK 或提示词修改。提供四项控制：响应内数据脱敏（含可选 ONNX 模型识别 PII）、破坏性语句 deny 列表、由 agent 评分会话风险的 Session Analyzer、高风险操作人工审批。支持 postgres/mysql/mongodb/grpc/mcp 等多种协议。限制：PII 检测基于模式、无事务上下文、端到端 TLS 不可检查。免费版限一条 guardrail 和一条 masking 规则。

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

- 响应内存内脱敏，请求不改写；含可选 ONNX PII 识别模型
- 破坏性语句拦截并返回可配置的 pgwire 错误，代理可读到拒绝原因
- 支持 12 种线路协议，WASM 插件可扩展自定义协议
- Helm chart 支持 Kubernetes 部署，控制平面可管理 sidecar 舰队

## 适用场景

- 让 AI 代理安全访问生产数据库，屏蔽客户敏感字段
- 拦截代理生成的破坏性 SQL 等危险操作
- 对高风险操作引入人工审批流程
- 在代理与数据之间建立协议级审计与风险评分

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: Runtime control for agents
> L77: - **Sidecar.** One binary (`hoop start sidecar`) next to each resource. Each listener decodes one wire protocol and
> L100: **Session Analyzer.** An agent scores every action's intent and syntax for risk before it executes. Local rules ru

## 星数曲线

```mermaid
xychart-beta
    title "hoophq/hoop 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 862 --> 895
    line [864, 867, 869, 870, 872, 873, 875, 874, 873, 877, 879, 883, 884, 886, 887, 891, 892, 893, 893]
```

2026-11-24 864 → 2026-12-23 893（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `41e11056f7f1` · [字段定义](../../DATASET.md)*
