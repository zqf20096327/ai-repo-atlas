# farilyaz/Stardust

⭐ 51 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**Rust 编写的国际象棋引擎，NNUE 评估输出走子决策**

用 Rust 从零编写的 UCI 国际象棋引擎，一个代码库构建两个可执行文件：Stardust 使用自对弈调优的手写剪枝，StarWanderer 用学习到的走子剪枝网络做实验性替代。两者共用每侧 1024 神经元的 NNUE 评估网络，训练数据来自自身对局、Lichess 人类对局及 Leela Chess Zero 公开训练数据。提供安装脚本、Cargo 源码构建与预编译压缩包，可接入任意支持 UCI 的棋类 GUI 或 python-chess。官方 Elo 数据为自测估计值，CCRL 正式等级分尚在等待收录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NNUE 评估网络（每侧 1024 神经元）内置于单个可执行文件
- 双引擎架构：手写剪枝与学习型走子剪枝并行实验
- 支持 UCI 协议、Syzygy 残局库路径与 Chess960 选项
- 提供浏览器对弈服务（cargo run -- serve）

## 适用场景

- 接入 Cute Chess / Arena / ChessBase 等 GUI 进行对弈
- 用 cutechess-cli 批量对局测试引擎等级分
- 在浏览器中与引擎对弈
- 研究 NNUE 与学习型剪枝的引擎实现

## 场景标签

 · 领域:游戏/引擎实现

## 证据(README 行号)

> L5:  A chess engine written from scratch in Rust.
> L15: Both use **the evaluator**, a neural network (NNUE, 1024 neurons per side) that scores each position and estimates 
> L73: Stardust speaks UCI, so any chess GUI or program can drive it. Its options are `Hash` (MB, default 256), `Threads`,

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 60
    line [14, 15, 16, 18, 19, 20, 21, 22, 56, 51]
```

2026-12-13 14 → 2027-01-01 51（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8bfcf50d95d1` · [字段定义](../../DATASET.md)*
