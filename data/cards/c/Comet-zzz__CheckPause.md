# Comet-zzz/CheckPause

⭐ 188 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Comet-zzz/CheckPause) · [官网](https://checkpause.com) · 个人维护 · 中文 README

**面向棋手的桌面国际象棋工具，LLM 解读引擎数据辅助复盘**

桌面端国际象棋应用：以 Stockfish 引擎逐着评分并给出局面标记与准确率统计，将引擎数据作为上下文交给 OpenAI 兼容模型，生成自然语言的走法解读问答；另有战术题训练、对弈、入门课程与对局记录模块。棋盘分析、对弈与本地题库无需账号和 API key 即可离线运行，仅 AI 问答需要自备 key 或使用云端托管档。提供 Windows 安装包与 macOS dmg，运行不需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stockfish 逐着评分，12 类走法标记与对局准确率统计
- 引擎数据作为上下文传给 OpenAI 兼容模型，生成走法问答
- 内嵌 Polyglot 开局库识别，谱着跳过引擎计算
- 战术题训练支持 Lichess CSV/FEN PGN 导入与云同步

## 适用场景

- 复盘自己的对局，理解关键决策偏差
- 无 AI key 时离线做引擎分析与对弈练习
- 导入 Lichess 题库进行战术训练
- 配置 DeepSeek 等兼容端点向教练提问

## 场景标签

 · 领域:游戏/棋类工具

## 证据(README 行号)

> L9: CheckPause uses Stockfish for analysis, then lets any OpenAI-compatible model translate the engine data into natural
> L82: > Analysis and board features work without an API key; only AI chat needs one.
> L111: - License: CheckPause is proprietary software — Copyright (C) 2026 CometZZZ, all rights reserved. See LICENSE. Bun

## 星数曲线

```mermaid
xychart-beta
    title "Comet-zzz/CheckPause 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 114 --> 194
    line [120, 130, 177, 188, 188]
```

2026-11-27 120 → 2026-12-12 188（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2f8a78c52eb8` · [字段定义](../../DATASET.md)*
