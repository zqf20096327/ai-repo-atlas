# jnamaya/SAFi

⭐ 72 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/jnamaya/SAFi) · [官网](https://selfalignmentframework.com/) · 组织维护 · 中文 README

**AI agent 治理网关：执行策略、管控工具调用并留审计记录**

面向运行 AI agent 的组织提供运行时治理网关：中心化服务器持有账户、组、RBAC 与不可覆盖的策略，agent 以瘦客户端在终端运行并通过 Linux bubblewrap / macOS sandbox-exec 沙箱执行，每个动作先过策略与审批门（R0–R4）再执行，全部决策写入哈希链审计日志。内置软件工程、安全、系统管理三个 agent，支持 /evaluate 外部 agent 接入网关与敏感标识符（信用卡/IBAN/ABA/SSN）确定性拦截。提供 CLI 脚本安装与 Docker 自托管，另有付费硬件一体机形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 策略门 + 沙箱执行：agent 只能提议动作，通过策略审批后才执行
- 哈希链、防篡改的统一审计日志与 Audit Hub / 监督复核队列
- /evaluate 外部 agent 网关，无需重构既有编排即可接入治理
- 敏感数据确定性检测（Luhn/mod-97 等校验）默认关闭、按组织启用

## 适用场景

- 企业内部部署编码/运维/安全 agent 时统一执行组织策略
- 为 agent 行为保留可审计的决策记录以配合合规流程
- 隔离环境下用本地模型运行受治理的 agent
- 将已有 agent 栈的输出路由到治理网关做策略审查与留痕

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: > Enforce written policies in real time, govern every tool call, and keep a tamper-evident audit trail of what your 
> L20: If you are an IT professional, think of SAFi as a **domain controller** for AI agents: a central server that holds 
> L93: - **External Agent Gateway (`/evaluate`):** Already have an agent stack? Route its drafts through SAFi's `/evaluate

## 星数曲线

```mermaid
xychart-beta
    title "jnamaya/SAFi 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 61 --> 73
    line [63, 62, 63, 62, 65, 67, 69, 70, 71, 72, 72]
```

2026-11-02 63 → 2026-12-05 72（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `47e8a58dc1c6` · [字段定义](../../DATASET.md)*
