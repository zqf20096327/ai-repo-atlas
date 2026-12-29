# kratu/wess_hmm

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/kratu/wess_hmm) · 个人维护

**量化研究者的 HMM+Wasserstein 市场状态检测框架**

将高斯 HMM 与 Wasserstein 距离聚类结合的市场机制推断框架，对实时行情特征（动量、波动率、ATR 归一化、滚动收益）输出 Trending/Range/Choppy/Transitional 四类状态标签。含离线训练模块、在线推理模块、多尺度平滑与熵-置信度门控逻辑、持久性治理器，以及诊断可视化脚本。需配置 OpenAlgo API key 获取实时数据，提供预训练模型文件，声明用于量化研究与教学，非生产交易信号生成器。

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

- HMM 时序概率推断 + Wasserstein 分布聚类的混合架构
- 熵-置信度门控与持久性治理器减少状态误翻转
- 预训练模型随仓库附带，含训练与推理完整脚本
- 提供 repo 级方法论论文与引用条目

## 适用场景

- 对日内行情做实时市场状态分段检测
- 量化研究中探索机制感知的交易策略
- 教学场景演示 HMM 与分布聚类的混合建模

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: This repository implements a **hybrid market regime inference system** combining **Hidden Markov Models (HMM)** with
> L9: It is designed for **real-time regime detection** and **quantitative market structure analysis** using compact, inte
> L209: This repository is meant for **quantitative research, algorithmic experimentation, and educational use**.

## 星数曲线

```mermaid
xychart-beta
    title "kratu/wess_hmm 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6718b860d1e1` · [字段定义](../../DATASET.md)*
