# Nasiko-Labs/nasiko

⭐ 11,916 · Rust · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/Nasiko-Labs/nasiko) · [官网](https://www.nasiko.com) · 组织维护

**为运行 AI 编码代理的团队提供发现、成本核算、模型路由与治理的运行时**

以单一服务器进程运行的 AI 代理运行时：发现机器上的编码代理（Claude Code、Codex、OpenCode、Cursor CLI），汇总其 token 用量与成本到统一面板，并提供模型路由（将代理请求指向用户自选的 provider key）、TokenOps（短期 token 发放、成本归因、负载压缩、OTel 端到端追踪）、治理（MCP 网关、访问控制、人工审批、流程护栏）与 A2A 代理部署编排。状态存于 Postgres/Redis/S3。README 声明非侵入式接入，无需在代码中封装 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发现本机编码代理并导入历史会话的成本报告
- LLM Router：代理只持有短期 token，provider/model/key 在服务端解析
- MCP 网关集中管理工具凭证与授权，支持 ask 级人工审批
- 内嵌 S3 支持、OCI registry，nasiko deploy 无需专有格式或 SDK

## 适用场景

- 团队统一核算各成员编码代理的模型开销
- 让 Claude Code 改用自己的 OpenAI key 运行
- 通过网关给代理分配工具并限制其调用
- 部署自己的 A2A 代理并做生命周期管理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Nasiko is the OpenRuntime for AI agents.
> L79: |**LLM Router**|Agents get a short-lived token, never a real API key. Provider, model and key are resolved on the s
> L106: calls happen. So it runs as a **single server process** that every agent call passes through, with

## 星数曲线

```mermaid
xychart-beta
    title "Nasiko-Labs/nasiko 星数(近 25 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 9203 --> 12218
    line [10189, 10584, 10771, 10903, 11339, 9454, 11945, 11967, 11962, 11957, 11950, 11942, 11932, 11951, 11958, 11957, 11955, 11948, 11938, 11930, 11924, 11925, 11922, 11916, 11916]
```

2026-10-29 10,189 → 2026-12-01 11,916（+1,727）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6215228ab0a6` · [字段定义](../../DATASET.md)*
