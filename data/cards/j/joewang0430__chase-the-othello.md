# joewang0430/chase-the-othello

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/joewang0430/chase-the-othello) · [官网](https://chase.wangjue.me) · 个人维护

**监督学习训练的黑白棋 AI：残差策略价值网络 + PUCT 搜索**

一个黑白棋引擎，由分阶段的残差策略-价值网络（8 个残差块、64 路策略头、tanh 价值头）、PUCT 树搜索与精确残局求解器构成。网络在约 3900 万个引擎标注局面（含 WTHOR 人赛棋谱）上以监督学习训练。README 报告了与 Edax 4.6 各级别的 200 局对比成绩，并列出各文件结构。安装为 git clone 后 pip 安装依赖；复现评估需另装 Edax 与 C 编译器。提供浏览器在线对弈页面与 Hugging Face 权重下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按子数分三阶段的残差策略-价值网络（2.62M/1.58M 参数）
- PUCT 搜索（c_puct=2.0）结合 10 空格以内精确求解器替代价值输出
- 约 3900 万局面监督训练，Edax level 21 标注，WTHOR 人赛数据增强对称性
- 权重托管在 Hugging Face，浏览器可在线对弈

## 适用场景

- 在浏览器与该黑白棋 AI 对弈
- 下载权重在本地运行对局
- 复现与 Edax 的对弈评估实验

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An Othello engine built from residual policy–value networks, PUCT tree search and an exact
> L4: endgame solver. The networks are trained by supervised learning on engine-labelled positions.
> L41: **Networks.** The game is split by disc count, and each stage has its own network: a residual

## 星数曲线

```mermaid
xychart-beta
    title "joewang0430/chase-the-othello 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-09 15 → 2026-12-24 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0991acfa25c5` · [字段定义](../../DATASET.md)*
