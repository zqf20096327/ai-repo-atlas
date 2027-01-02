# Nasiko-Labs/nasiko

⭐ 11,808 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Nasiko-Labs/nasiko) · [官网](https://www.nasiko.com) · 组织维护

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
    title "Nasiko-Labs/nasiko 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11804 --> 11925
    line [11915, 11911, 11907, 11901, 11897, 11890, 11886, 11883, 11879, 11873, 11868, 11867, 11862, 11860, 11855, 11854, 11851, 11845, 11843, 11840, 11836, 11834, 11828, 11825, 11818, 11814, 11814]
```

2026-12-04 11,915 → 2027-01-02 11,814（-101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6215228ab0a6` · [字段定义](../../DATASET.md)*
