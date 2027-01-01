# 51bodila/multi-model-cheat-codes

⭐ 118 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/51bodila/multi-model-cheat-codes) · 个人维护

**为编码 agent 配置强模型+廉价模型协作的提示与配置合集**

收录 Anthropic、OpenAI、Google 官方文档中'脑模型+工作者模型'配对方式的配置文件与提示：支持 Claude Code、Codex、Antigravity 三个工具，每个提供现成 settings/agent 文件、示例 prompt、API 价格与适用边界说明，并附 SOURCES.md 溯源与撤销步骤。使用方式为粘贴一行指令让 agent 读取 SETUP.md 自动配置，不适用于纯网页聊天应用。2026 年 12 月在三个工具的特定版本上实测通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工具的现成配置文件（settings、subagents、编排规则）
- 三个公司官方文档原文引用与 SOURCES.md 逐条溯源
- 一行粘贴指令触发 agent 自动生成并确认修改方案
- limits 目录记录多 agent 不适用场景与各套餐额度

## 适用场景

- 让 Claude Code/Codex/Antigravity 按官方推荐跑多模型分工
- 查询各套餐下强弱模型的消息额度与价格对比
- 配置后不满意时按 SETUP.md 一键撤销还原

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Stop running one model on every task.** These are the official ways Anthropic, OpenAI and Google pair a strong
> L16: Read SETUP.md in github.com/51bodila/multi-model-cheat-codes and set up the official multi-model setup for the app 
> L40: |Folder|What's in it|

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/multi-model-cheat-codes 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 81 --> 121
    line [84, 111, 113, 114, 115, 116, 118, 118]
```

2026-12-20 84 → 2027-01-01 118（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1a292a907a69` · [字段定义](../../DATASET.md)*
