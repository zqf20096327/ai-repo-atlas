# salmiyounes/Sisyphus

⭐ 23 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/salmiyounes/Sisyphus) · [官网](https://lichess.org/@/Sisyphus-engine) · 个人维护

**给棋类开发者与爱好者的 C 后端 Python 国际象棋引擎与库**

Sisyphus 是一个 C 后端、Python 接口的国际象棋引擎与库，实现 UCI 协议以接入支持该协议的棋类 GUI。库功能包括走子生成与验证、FEN 解析与生成、将军/将杀/逼和/子力不足判和检测、攻击格计算与 perft 性能测试。搜索侧采用位棋盘表示，配合 Negamax、PVS、置换表、多种剪枝与走子排序技术，评估使用 PST 与 PeSTO 框架。通过 git clone 后 pip install 安装，需要 Python 3.11+ 和 C 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 UCI 协议，可接入支持该协议的棋类 GUI
- 位棋盘与 Magic Bitboards 棋盘表示
- Negamax/PVS/置换表/空着剪枝/静态交换评估等搜索与排序技术
- 提供走子生成、FEN 解析、将杀/逼和检测等库功能

## 适用场景

- 在自己的 Python 项目中做走子生成与规则验证
- 通过 CuteChess 等 UCI GUI 与引擎对弈
- 在国际象棋编程学习中参考搜索与评估实现

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L33: Sisyphus is a chess engine and library that combines the raw performance of **C** with the flexibility and ease of 
> L34: It features a simple implementation of the `Universal Chess Interface (UCI) <https://en.wikipedia.org/wiki/Universa

## 星数曲线

```mermaid
xychart-beta
    title "salmiyounes/Sisyphus 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aa7720b9325e` · [字段定义](../../DATASET.md)*
