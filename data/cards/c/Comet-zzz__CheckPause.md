# Comet-zzz/CheckPause

⭐ 254 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Comet-zzz/CheckPause) · [官网](https://checkpause.com) · 个人维护 · 中文 README

**国际象棋训练桌面应用，用 LLM 解读引擎分析**

基于 PySide6 的跨平台国际象棋桌面软件：内置 Stockfish 引擎逐着评分与局面分析，配套开局库、等级分对弈、题库训练与对局统计；核心特色是把引擎评估数据交给 OpenAI 兼容的 LLM，生成自然语言的着法讲解，帮助用户理解决策偏差。分析、离线对弈与本地题库无需账号即可使用；云端账号提供在线题库、成绩同步与托管 AI 层。Windows/Linux 提供安装包，引擎与资源全部捆绑。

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

- Stockfish 后台逐着评分，12 级着法评级与准确率统计
- 引擎数据作为上下文传给 OpenAI 兼容 LLM，生成局面讲解
- 支持 OpenAI、OpenRouter 及本地模型，用户自填 API key
- 本地分析与 API key 保留在本机，提供离线模式

## 适用场景

- 复盘对局时让 AI 用自然语言解释着法失误
- 离线进行引擎分析、题库训练与人机对弈
- 通过云端账号同步题库等级分与错误记录

## 场景标签

 · 领域:游戏/棋牌训练工具

## 证据(README 行号)

> L6:  CheckPause uses Stockfish for analysis, then lets any OpenAI-compatible LLM turn the data into natural-language exp
> L79:  Board analysis, offline play and local puzzles work without an account; signing in syncs puzzle ratings and mistak

## 星数曲线

```mermaid
xychart-beta
    title "Comet-zzz/CheckPause 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 107 --> 267
    line [120, 130, 177, 188, 200, 230, 254, 254]
```

2026-11-27 120 → 2026-12-22 254（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9598b46bded9` · [字段定义](../../DATASET.md)*
