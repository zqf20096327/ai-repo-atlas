# Dirgha-AI/dirgha

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Dirgha-AI/dirgha) · [官网](https://dirgha.ai) · 组织维护

**本地运行的编码 agent：每次工具调用有规则、审批与可离线验证的回执**

Dirgha 是运行在终端与桌面的完整编码 agent，核心机制为五个顺序执行的环节：工具调用前的确定性策略门（Dirgha Guard）、绑定动作摘要的审批、沙箱执行、可离线验证的 Ed25519 签名回执链（Merkle 检查点），以及以合同形式设定的支出上限。通过 developer/safe-dev/team/enterprise/robotics 五档 profile 渐进治理，组织策略可用只读文件锁定；另提供 loopback 网关，供既有编码 agent 的调用经同一门检查。控制平面当前为单主机 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次工具调用前经确定性策略门检查，拒绝时指明命中的规则
- 每个动作生成 Ed25519 签名回执，dirgha evidence verify 可离线验证
- 审批绑定动作摘要，静默即拒绝，请求 45 秒过期
- loopback 网关让 Anthropic-wire/OpenAI-wire 编码 agent 的调用经同一门

## 适用场景

- 对 shell、文件写入、git push 与 MCP 调用执行代码级边界而非提示词约束
- 在无网络/隔离环境中配合本地模型运行编码 agent
- 团队共享仓库中对高风险动作强制审批并留存可验证记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A complete coding agent for the terminal and desktop, against any model provider you hold a key for or a local model
> L9: Five mechanisms run in order: a deterministic policy gate checks a human-authored rule (Dirgha Guard, the `lokahi` m

## 星数曲线

```mermaid
xychart-beta
    title "Dirgha-AI/dirgha 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `10debec0f1fb` · [字段定义](../../DATASET.md)*
