# jnamaya/SAFi

⭐ 75 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/jnamaya/SAFi) · [官网](https://selfalignmentframework.com/) · 个人维护 · 中文 README

**AI agent 治理网关：实时策略管控、工具调用审核与审计留痕**

客户端-服务器架构的 agent 治理网关：中央服务器集中管理身份（SSO/LDAP/SCIM）、RBAC、版本化策略与 hash 链审计记录，终端上的 safi-cli 以瘦客户端方式在 OS 级沙箱（Linux bubblewrap/macOS sandbox-exec）中执行 agent 操作。每个工具调用与决策先经策略门控（R0–R4）再执行，全部留痕可审计。内置软件工程、安全、系统管理三个 agent，支持 RAG 知识库与 /evaluate 外部 agent 接入。提供 Docker 自托管服务器与 runsafi.com 的 SAFi Core 一体机。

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

- 策略门控的工具调用执行，决策写入 hash 链防篡改审计日志
- OS 级沙箱与默认最小权限（工作区外写入被禁止）
- 内置三个绑定版本化策略的生产 agent，支持自定义与外部 agent 网关 /evaluate
- 确定性敏感数据检测（Luhn/ISO 13616 等校验和，默认关闭按需启用）

## 适用场景

- 企业内部对运行中的 AI agent 实施统一策略管控与审计
- 金融/医疗等受监管行业构建满足 SEC/EU AI Act/HIPAA 要求的 agent 运行环境
- 已有 agent 栈通过 /evaluate 网关接入策略审核与审计记录
- 离线/本地化部署场景下运行受治理的本地模型 agent

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L1: # SAFi: The governance gateway for AI agents
> L20: If you are an IT professional, think of SAFi as a **domain controller** for AI agents: a central server that holds 
> L108: - **Controlled Execution:** The AI can never run commands on your servers directly. It can only *propose* actions,

## 星数曲线

```mermaid
xychart-beta
    title "jnamaya/SAFi 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-22"]
    y-axis "stars" 61 --> 76
    line [63, 62, 65, 67, 69, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-23 63 → 2026-12-22 75（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e95cdb535817` · [字段定义](../../DATASET.md)*
