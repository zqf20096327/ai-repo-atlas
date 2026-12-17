# Comet-zzz/CheckPause

⭐ 188 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Comet-zzz/CheckPause) · [官网](https://checkpause.com) · 个人维护 · 中文 README

**内置引擎分析+LLM 解说的国际象棋桌面应用**

基于 PySide6 的国际象棋桌面应用，内置 Stockfish 引擎逐着评分、Polyglot 开局库、12 级着法评级与整局准确率统计，支持标准与 Chess960。引擎数据作为上下文传给 OpenAI 兼容 API 的 LLM，用自然语言解释着法与评估。附带在线/离线题目训练、100–3000 ELO 对弈、云端账号同步（题目评分与错误记录）、托管 AI 层级。Windows/Linux 提供安装包，引擎与资源全部捆绑，无需 Python 环境；本地分析与 API key 不上传。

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

- Stockfish 后台逐着评分 + 12 级着法评级与准确率统计
- 引擎数据作上下文的自然语言问答，兼容任何 OpenAI API 模型
- 云端账号同步题目评分/错误，或完全离线使用
- 捆绑 Stockfish、开局库与全部资源，无需额外环境

## 适用场景

- 复盘对局时让 AI 用自然语言解释我的着法偏差
- 无账号离线做题目训练和导入自己的题库
- 按 ELO 调节与引擎对弈练习

## 场景标签

 · 领域:游戏/棋类工具

## 证据(README 行号)

> L6:  CheckPause uses Stockfish for analysis, then lets any OpenAI-compatible LLM turn the data into natural-language exp
> L55:  A 100–3000 ELO slider; 1320 and above is calibrated by Stockfish's own Elo limiter, and below that Skill Level and
> L72: Requirements: Windows 10/11 (x64) or Linux (x64, glibc 2.35+ / Ubuntu 22.04 or newer). No Python needed — Stockfish

## 星数曲线

```mermaid
xychart-beta
    title "Comet-zzz/CheckPause 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17"]
    y-axis "stars" 114 --> 194
    line [120, 130, 177, 188, 188]
```

2026-11-27 120 → 2026-12-17 188（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ac9e54019c9c` · [字段定义](../../DATASET.md)*
