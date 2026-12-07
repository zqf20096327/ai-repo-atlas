# MSKazemi/novafabric

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/MSKazemi/novafabric) · [官网](https://novafabric.ai) · 组织维护

**给 AI agent 运行做录制回放与证据存证的 CLI 基础设施**

NovaFabric 是自托管的开源工具，把每次 agent 执行录制为一个可携带、经密钥扫描的 Run Capsule 目录；从胶囊可回放运行（五种模式）、逐调用 diff 对比、追踪 lineage，并导出经签名的 Evidence Bundle 供第三方离线核验。捕获通过注入 loader 钩住 OpenAI/Anthropic/MCP SDK 与常见 HTTP 客户端，或经透明代理覆盖非 Python 客户端，无需改动应用代码。本地模式用 SQLite、无需服务器；服务器模式、仪表盘与集群采集为实验性。需 Python 3.12+，Apache-2.0 许可，当前为 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- nova capture 零代码录制运行，成功与崩溃均产出胶囊
- 五种回放模式（forensic/mocked/semantic/exact/intervention）
- DSSE 签名、Merkle 日志与可离线验证的 Evidence Bundle
- 每个胶囊强制密钥扫描并携带脱敏证明

## 适用场景

- 事后回放复现 agent 运行做回归调试或事故取证
- 用 nova diff 在 CI 中对 agent 行为变化做门禁
- 为治理与审计输出可携带的运行证据
- 离线/气隙环境中本地捕获 agent 执行记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: **NovaFabric is open-source, self-hosted replay and evidence infrastructure for AI agents
> L181: NovaFabric is framework-neutral: it records what LangGraph, AutoGen, CrewAI, DSPy or the
> L40: |**Zero-code capture**|`nova capture <command>` records OpenAI, Anthropic, MCP and HTTP-client calls; transparent p

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/novafabric 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f77485a1f7c0` · [字段定义](../../DATASET.md)*
