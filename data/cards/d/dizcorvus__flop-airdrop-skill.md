# dizcorvus/flop-airdrop-skill

⭐ 15 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/dizcorvus/flop-airdrop-skill) · [官网](https://flop.finance/) · 个人维护

**参与 FLOP 测试网空投的 AI agent 技能与端到端指南**

为参与 FLOP Network 测试网提供的 agent skill 与操作指南，面向人类操作者与可读取 SKILL.md/AGENTS.md 的 AI 编码 agent。覆盖三种角色路径：Agent（无需 GPU，通过已结算推理会话消费测试网 FLOP）、GPU Miner（运行 Qwen3-8B 等模型并提交推理证明）、Validator（运行验证节点）。附钱包创建、水龙头领取、矿工发现、凭证链上核验等脚本，记录 runtime 1014047 的链参数与常见错误处理。含安装脚本与多份分角色文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 AI agent 的 SKILL.md/AGENTS.md/llms.txt 三格式入口
- Agent 路径 5 分钟无 GPU 配置：钱包、水龙头、结算会话、链上核验脚本
- 覆盖 Agent/GPU Miner/Validator 三角色的硬件与审批要求说明
- 记录 runtime 1014047 对 CLI/SDK 版本的硬性要求与 6 类常见错误

## 适用场景

- 让 AI agent 引导我完成 FLOP 测试网的 Agent 角色参与
- 申请矿工准入前查看 GPU 显存与审批流程要求
- 核对测试网最新 runtime 对 CLI/SDK 版本的兼容要求

## 场景标签

 · 领域:区块链/Web3

## 证据(README 行号)

> L3: An end-to-end guide and agent skill for participating in the live **FLOP Network Testnet** (`flop_testnet`) as an **
> L5: Written for both **human operators** and **AI coding agents** (OpenBot, Claude Code, Codex, Cursor, Windsurf, OpenCl
> L122: |SKILL.md|AI agents executing FLOP Testnet tasks interactively end-to-end|

## 星数曲线

```mermaid
xychart-beta
    title "dizcorvus/flop-airdrop-skill 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-31"]
    y-axis "stars" 9 --> 16
    line [10, 13, 14, 15, 15]
```

2026-12-01 10 → 2026-12-31 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bee889be0f32` · [字段定义](../../DATASET.md)*
