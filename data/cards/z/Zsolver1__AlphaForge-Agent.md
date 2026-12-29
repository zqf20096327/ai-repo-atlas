# Zsolver1/AlphaForge-Agent

⭐ 13 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Zsolver1/AlphaForge-Agent) · 个人维护 · 中文 README

**A股量化因子挖掘与个股打分荐股的 Agent 框架**

面向 A 股的自进化量化 Agent 框架，功能涵盖离线正交因子挖掘、个股 0–100 截面打分与逐因子归因、6 路动态配额的多路荐股。关键机制包括零 eval 的 AST 安全沙箱回测（内置 T+1、涨跌停、交易成本）、Evidence-ID 确定性填数、带冲突门控的可验证持久记忆、多轮在线 GRPO 训练。提供双轨 CLI：合成演示包一键启动，或本地拉取真实行情后运行完整评测与 MCP 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 eval AST 沙箱回测，内置 T+1/涨跌停/ST 过滤与交易成本
- Evidence-ID 确定性填数与否定感知合规红线
- 多轮在线 GRPO（Agentic RL）训练与验证门控技能记忆
- 提供 FastMCP Server 供外部 Agent 调用

## 适用场景

- 在本地拉取真实 A 股行情后做因子挖掘与回测
- 对个股生成可解释打分与逐因子归因
- 生成多路可控的主动荐股组合并做反事实解释
- 通过 MCP 供外部 Agent 调用查股与荐股能力

## 场景标签

`金融量化` `Agent 框架` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L3: **面向 A 股的自进化量化因子挖掘、个股可解释打分与可控多路主动荐股 Agent 框架**
> L19: `AlphaForge-Agent` 将**离线正交因子自进化**、**在线个股真实打分**与**搜推级多路可控荐股**融为一体，带来四大生产级优势：

## 星数曲线

```mermaid
xychart-beta
    title "Zsolver1/AlphaForge-Agent 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 13, 13]
```

2026-12-27 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dca04c50faba` · [字段定义](../../DATASET.md)*
