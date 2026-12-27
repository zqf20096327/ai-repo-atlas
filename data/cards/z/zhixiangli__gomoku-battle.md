# zhixiangli/gomoku-battle

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/zhixiangli/gomoku-battle) · 个人维护 · 中文 README

**跨语言五子棋 AI 对战平台：接入自定义 agent 比赛并算 Elo**

以 Java/Python 实现的五子棋（15×15 自由规则）对战平台：内置 Alpha-Beta 搜索 agent 与 AlphaZero（MCTS+神经网络，经子模块与 Python 适配器接入），并通过行式 stdio NDJSON 协议以子进程方式接入任意语言编写的自定义 agent。提供 JavaFX 桌面看板、无头锦标赛模式（批量对局、Elo 计分板、JSONL 对局记录）、协议合规校验脚本，以及 random/greedy/LLM 三个示例 bot。需 Java 25 编译构建；AlphaZero 为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- stdio NDJSON 协议接入任意语言的 agent，支持子进程懒启动、超时与失败判定
- 无头锦标赛模式批量对局并输出 Markdown Elo 计分板与 JSONL 记录
- 内置 Alpha-Beta（深度 7）与 AlphaZero 两类参考 agent，含预检脚本
- 提供 verify_agent.py 协议校验与三个 Python 标准库示例 bot

## 适用场景

- 给自写的五子棋 AI 接入对战平台并校验协议
- 批量跑两个 AI 的对局并统计 Elo
- 在桌面看板里人机或 AI 对 AI 下棋

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L10: Gomoku Battle is an Apache-2.0 Java and Python Gomoku (five-in-a-row) AI arena that runs human players, built-in Al
> L141: ## AI Agent Protocol (stdio NDJSON)

## 星数曲线

```mermaid
xychart-beta
    title "zhixiangli/gomoku-battle 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-28 21 → 2026-12-27 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5857c1a9a3f7` · [字段定义](../../DATASET.md)*
