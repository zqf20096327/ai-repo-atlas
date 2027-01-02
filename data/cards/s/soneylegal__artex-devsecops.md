# soneylegal/artex-devsecops

⭐ 7 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/soneylegal/artex-devsecops) · 个人维护

**给 DevSecOps 团队的受监督自主渗透测试控制平面**

自托管的自主渗透测试平台，围绕引擎构建信任控制平面：Ed25519 签名范围策略、人工审批（目标门/范围/拦截操作）、每任务隔离 worker 与出网代理、硬性 token/轮次预算、链式审计与证据存储，并导出 SARIF/OCSF 报告接入 CI。默认监督模式运行，敏感操作需人工决策；生产栈通过 Docker Compose 部署，LLM 密钥仅由受治理网关 gw-llm 持有，面向拥有授权目标的 DevSecOps/安全运营团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名范围 + 目标门/范围人工审批，代理仅在授权范围内运行
- 每任务隔离 worker 与出网代理：临时 token、DNS pinning、allowlist/deny-list
- token/轮次预算硬停与链式审计、证据存储
- gw-llm 受治理模型网关：唯一持有 LLM 密钥，支持脱敏与故障切换

## 适用场景

- 对自己拥有的系统执行有授权记录的自主渗透测试
- 在 DevSecOps 流水线中以 SARIF/OCSF 形式接入扫描发现
- 需要人工审批与审计留痕的代理安全任务管控

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **ARTEX** is a self-hosted autonomous pentesting platform with a trust control plane around the engine: signed scop
> L176: |`gw-llm`|Governed model gateway: sole holder of the LLM key, profiles/fallback, classification, redaction, and bu
> L181: An execution flows as: **manifest → signed policy → provisioning → human approvals → isolated worker/egress → LLM 

## 星数曲线

```mermaid
xychart-beta
    title "soneylegal/artex-devsecops 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [8, 7, 7]
```

2026-12-30 8 → 2027-01-02 7（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `609d48a2dfe8` · [字段定义](../../DATASET.md)*
