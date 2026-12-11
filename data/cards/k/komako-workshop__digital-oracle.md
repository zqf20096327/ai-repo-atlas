# komako-workshop/digital-oracle

⭐ 924 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/komako-workshop/digital-oracle) · [官网](https://oracle.komako.me) · 个人维护 · 中文 README

**给 AI agent 用的技能：读 24 个免密钥金融数据源回答市场概率问题**

以 SKILL.md 形式分发的 agent 技能，让用户的 AI agent 从市场价格而非新闻观点回答概率类问题（衰退概率、金价、AI 泡沫等）。核心机制：24 个零 API 密钥数据提供方并行抓取，每个信号先在代码中算成 SignalCard（数值、数据日期、7/30 天变化、方向、陈旧标记），模型只做解读不做算术；按 24 源信号图谱路由、分层加权证据、报告以可证伪条件收尾。附 Python 包与 CLI。限制：22/24 提供方仅用标准库，Yahoo 相关功能需 yfinance（经 uv 自动供给）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个数据源全部免费且不需要 API 密钥
- 信号在代码中确定性计算为 SignalCard，模型不自行做数值运算
- 8 个预设主题快照一次并行抓取（recession/gold/btc_crypto/ai_bubble 等）
- 提供 pip 安装的 Python 包与 digital-oracle CLI

## 适用场景

- 问 agent「明年美国衰退概率是多少」并要求给出带日期证据的报告
- 快速查看黄金、BTC、中国宏观等主题的市场定价快照
- 将同一数据源作为 Python 库或命令行工具独立使用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **An Agent Skill that answers "what are the odds?" from market prices instead of opinions.**
> L19: Ask your agent *"Will the US enter a recession next year?"* and most will summarise the news. Digital Oracle makes 
> L51: **Requirements:** Python 3.10+. Twenty-two of the twenty-four providers — and all signal cards, topic snapshots and

## 星数曲线

```mermaid
xychart-beta
    title "komako-workshop/digital-oracle 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 911 --> 925
    line [912, 913, 914, 915, 916, 917, 916, 917, 919, 920, 924, 924]
```

2026-11-12 912 → 2026-12-11 924（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0384a60757fa` · [字段定义](../../DATASET.md)*
