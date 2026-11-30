# swcstudiospace/PumpGrok

⭐ 86 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/swcstudiospace/PumpGrok) · 组织维护

**面向加密交易者的 Solana memecoin 多智能体研究台（agent 指令包）**

PumpGrok 是打包为 agent 指令、35 个技能、安全章程与只读 Python 辅助工具的十席位 Solana memecoin 交易台，需加载到宿主 agent 运行时（Grok Bot、Cursor、Claude Code 或 Grok Build）中使用。它自身不是交易机器人或签名器：私钥不进入系统，仅人审批的 ticket 可发送；默认 research 模式，paper 级别为模拟成交，无实盘级别。CLI 只读取 Jupiter 报价、铸币权限等数据并写本地账本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十专家席位（CHIEF/SCOUT/RISK/WHALE 等）与 35 个 SKILL.md 技能
- 强制章程：RISK 否决、ticket 人工审批、单一发送、无私钥
- 只读操作 CLI 读取 Jupiter 报价与链上权限，写本地 paper 账本 sqlite
- 为四类宿主运行时提供插件清单，支持轮询与事件两种唤醒模式

## 适用场景

- 用 agent 运行时搭建 memecoin 纸面交易研究台
- 以只读方式筛选代币并做风险审计流程演练
- 记录与追踪交易台决策与模拟账本

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5: PumpGrok is a ten-seat Solana memecoin trading desk packaged as agent instructions, 35 skills, a hard security const
> L18: - Plugin manifests for Grok Bot (`plugin.json`), Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), and G

## 星数曲线

```mermaid
xychart-beta
    title "swcstudiospace/PumpGrok 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 12 --> 92
    line [23, 27, 29, 32, 34, 18, 42, 54, 56, 58, 60, 63, 66, 68, 70, 73, 75, 76, 77, 79, 81, 82, 84, 86]
```

2026-10-28 23 → 2026-11-30 86（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4f0ffaf5dc8b` · [字段定义](../../DATASET.md)*
