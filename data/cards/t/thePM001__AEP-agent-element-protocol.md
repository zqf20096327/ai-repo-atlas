# thePM001/AEP-agent-element-protocol

⭐ 40 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**给 AI agent 加确定性零信任输出管控的治理协议**

AEP 是一个参考协议库，位于 agent 与其可操作接口（工具、工作流、REST API、基础设施等）之间：模型输出被封装为加密签名的 capsule，经 Base Node 内核的统一校验通道（15 道检查墙）单次裁决，deny 为默认值，仅合规动作才被执行并写入 SQLite 运行时账本；agent 主机命令在 gVisor 沙箱内运行。包含 20 个编号组件（扫描、审计账本、模型网关、经济预算、TLA+ 形式化模型等），组件就绪度自评从 Active - Hardening 到 Prototype / Unwired 不等。面向构建 agent 系统的开发者，提供 Docker 部署与 CLI 初始化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Base Node 内核对每个动作做单次确定性裁决，deny 为默认
- 动作封装为加密签名 capsule，经 15 道检查墙统一校验
- agent 主机命令在 gVisor 沙箱内按策略运行
- 20 个组件含审计账本、内容扫描、模型网关与 TLA+ 形式化模型

## 适用场景

- 为执行敏感操作（调用 API、变更基础设施）的 agent 加执行闸门
- 给编码 agent 建立带扫描与审计的受控变更流程
- 对 agent 提案内容扫描密钥与个人数据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: AEP (Agent Element Protocol) is an advanced deterministic mechanism for total control of AI output. An agent does n
> L98: |17|Model Gateway|Active - Hardening|88 %|The governed route for model calls to several providers, with checks on t

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2027-01-02 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6a91fc13c208` · [字段定义](../../DATASET.md)*
