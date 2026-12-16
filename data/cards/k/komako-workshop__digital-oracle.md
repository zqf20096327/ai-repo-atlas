# komako-workshop/digital-oracle

⭐ 1,033 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/komako-workshop/digital-oracle) · [官网](https://oracle.komako.me) · 个人维护

**给 AI agent 用的预测市场与宏观金融数据技能包**

以 SKILL.md 形式发布的 agent 技能：内置 24 个零 API key 的免费数据源（Polymarket、Kalshi、FRED、CFTC、CBOE、NY Fed、Hyperliquid 等），供 Claude Code、Cursor、Codex、Gemini CLI 等 agent 读取预测市场赔率与宏观数据。核心机制是把数值计算留在 Python 代码中，生成带数据日期、陈旧标记、7/30 天变化与方向的确定性 SignalCard，避免模型做算术；另提供 8 个预设主题快照和可独立使用的 Python 包与 CLI。运行要求 Python 3.10+，22 个源仅用标准库。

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

- 24 个免费数据源，全部无需 API key
- SignalCard 机制：数值变化在代码中确定性计算，附带 [STALE] 陈旧标记
- 8 个预设主题快照（recession/gold/ai_bubble 等）一次并行取数
- 可脱离 agent 作为 Python 包和 CLI 使用（pip install .）

## 适用场景

- 让 Claude Code 或 Cursor 直接查询 Polymarket/Kalshi 赔率并生成分析
- 检查衰退、美联储利率、黄金、AI 泡沫等主题的市场定价
- 把 FRED、CFTC 等宏观数据接入自己的 agent 工作流

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **A prediction market and macro forecasting skill for AI agents. Compare Polymarket and Kalshi odds with signals fro
> L29: That one command works for Claude Code, Cursor, Codex, Gemini CLI and other agents — add `-a claude-code` (or anoth
> L49: **Requirements:** Python 3.10+. Twenty-two of the twenty-four providers — and all signal cards, topic snapshots and

## 星数曲线

```mermaid
xychart-beta
    title "komako-workshop/digital-oracle 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 903 --> 1030
    line [913, 914, 915, 916, 917, 916, 917, 919, 920, 924, 938, 957, 981, 997, 1020]
```

2026-11-17 913 → 2026-12-16 1,020（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `731239e597db` · [字段定义](../../DATASET.md)*
