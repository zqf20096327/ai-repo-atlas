# qianhaoq/dota2.ai

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 组织维护 · 中文 README

**Dota 2 玩家赛后复盘：解析 .dem 回放给出带证据的改进建议**

dota2.ai 是面向 Dota 2 玩家的赛后复盘工具（当前 v165）：下载并解析 Valve/完美世界的 .dem 回放，调用 23 个查询工具配合补丁对应的技能与物品机制数据，在代码中核验时间戳、数值和引用后输出本局问题与改进方案。提供 Web、JSON API、CLI 和 MCP 四种使用方式，输出支持英文、简体中文、俄文、西班牙文。还包含 31 英雄 PvE（N5）图鉴、N5 胜率样本、社区论坛与零 PII 的使用统计页。自托管与开发说明见 README Self-Host & Dev 章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 解析 .dem 回放并逐条核验时间戳与数值后给出复盘结论
- Web、JSON API、CLI、MCP 四种使用方式
- 31 英雄 N5 PvE 图鉴与经核验的通关配置
- 多语言输出（英/简中/俄/西）

## 适用场景

- 复盘自己的失败或险胜对局，找出具体问题
- 查询英雄在 N5 PvE 的出装、技能与通关打法
- 通过 MCP/CLI/API 将复盘能力接入自己的工作流

## 场景标签

 · 领域:游戏/电竞

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v165`). Instead of guessing from end-of-game KDA, it downloads a
> L30: - **Focused Homepage, Community Discussions & Live Usage Monitor**: Lightweight landing page (`/`) with an interact

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 11 --> 40
    line [13, 27, 30, 31, 32, 33, 34, 35, 37, 38, 38]
```

2026-12-02 13 → 2026-12-21 38（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8f470293210d` · [字段定义](../../DATASET.md)*
