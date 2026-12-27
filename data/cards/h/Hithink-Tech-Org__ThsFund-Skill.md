# Hithink-Tech-Org/ThsFund-Skill

⭐ 74 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Hithink-Tech-Org/ThsFund-Skill) · 组织维护 · 中文 README

**同花顺爱基金官方交易 Skill：让 AI 查持仓、买卖基金**

同花顺爱基金官方发布的 Agent Skill，附带 Python SDK（aijijin CLI）。装入支持 Agent Skills 的 AI 工具后，可通过对话查询持仓与收益、申购赎回、撤单、核对 7 天 1.5% 赎回费并预警持有天数；通过同花顺钱包申购大部分场外基金享 0 折申购费。默认只读、每笔下单需人工确认，可选开启带付款方式、单笔上限、有效期的快捷交易。需 Python 3.7+，经同花顺 App 完成授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式查持仓、申购、赎回、撤单，仓库自带 Python SDK
- 卖出前自动核对每笔份额持有天数并标红预警 7 天 1.5% 赎回费
- 默认只读与人工确认，快捷交易可自定义上限与有效期
- 支持 Claude Code、Codex、Cursor 等客户端 Skills 目录安装

## 适用场景

- 在 AI 工具里直接查询爱基金持仓与今日盈亏
- 定投前核查持有天数避开惩罚性赎回费
- 用只读模式做多基金重仓穿透体检
- 按预设规则让定时任务或策略自动申购

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L21: `thsfund` 是同花顺爱基金官方交易 Agent Skill（仓库自带 Python SDK）。装进支持 Agent Skills 的 AI 工具后，查持仓、避开 7 天 1.5% 赎回费、买卖基金和撤单都能直接打字搞定；通
> L79: 常见客户端目录：`Claude Code` `~/.claude/skills/` · `Codex` `~/.codex/skills/` · `Cursor` `~/.cursor/skills/` · 更多目录与排查见 安装

## 星数曲线

```mermaid
xychart-beta
    title "Hithink-Tech-Org/ThsFund-Skill 星数(近 13 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 79
    line [10, 33, 53, 60, 62, 64, 67, 69, 70, 71, 72, 73, 73]
```

2026-12-09 10 → 2026-12-27 73（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `63e11a86c673` · [字段定义](../../DATASET.md)*
