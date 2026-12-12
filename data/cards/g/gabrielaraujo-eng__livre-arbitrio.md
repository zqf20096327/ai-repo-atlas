# gabrielaraujo-eng/livre-arbitrio

⭐ 3 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/gabrielaraujo-eng/livre-arbitrio) · [官网](https://gabrielaraujo-eng.github.io/livre-arbitrio/) · 个人维护

**浏览器石头剪刀布游戏：AI 学习你的出招模式**

纯 HTML/CSS/JavaScript 实现的静态网页游戏，玩家与一个学习其出招模式的 AI 对局石头剪刀布。每次点击前，前馈神经网络基于最多五轮历史计算预测，另有频率、重复、马尔可夫转移、序列、循环等多个预测器，按表现调整权重。状态与权重存于浏览器 localStorage，无依赖、无构建、无 API、无游戏服务器，Node.js 自带 test runner 运行测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前馈神经网络 + 多预测器（频率/马尔可夫/序列/循环）加权融合
- 零依赖：无构建、无 API、无游戏服务器，学习状态存 localStorage
- Node.js 原生 node --test 运行测试，无需安装依赖
- GitHub Pages 网页直接可玩

## 适用场景

- 在浏览器里玩一个会学习自己出招习惯的石头剪刀布
- 查看每轮 AI 的预测与模型估计如何随对局更新
- 作为无依赖前端机器学习示例阅读源码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: > Pedra, papel e tesoura no navegador, contra uma IA que aprende seus padrões. Feito com HTML, CSS e JavaScript puro
> L22: Antes do clique, o jogo calcula um palpite sem mostrá-lo. Uma pequena rede neural feed-forward aprende com até cinc

## 星数曲线

```mermaid
xychart-beta
    title "gabrielaraujo-eng/livre-arbitrio 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `40c6cb3d2340` · [字段定义](../../DATASET.md)*
