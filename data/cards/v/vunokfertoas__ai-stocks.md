# vunokfertoas/ai-stocks

⭐ 392 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/vunokfertoas/ai-stocks) · [官网](https://vunokfertoas.github.io/ai-stocks/) · 个人维护

**给投资者的开源股票排名 CLI：为 AI 股票打增长/动量/估值分**

Python CLI 工具，基于内置快照 CSV 对 NVIDIA、AMD、Broadcom、Microsoft、Meta 等 AI 相关美股按增长、动量、估值维度加权打分并排名，输出可解释的因子分数，数据离线可用。覆盖 Nasdaq 与 NYSE 的 AI 相关股票，可添加 S&P 500、道琼斯、恒生指数、日经 225 的股票代码。通过 git clone 加 pip 安装依赖后以 python -m 方式运行。README 声明仅供教育与信息用途，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 AI 相关美股按增长/动量/估值加权打分排名
- 输出可解释的因子分数
- 内置离线快照 CSV，无需联网取数
- 支持 Nasdaq/NYSE 并可扩展 S&P 500、道指、恒指、日经成分

## 适用场景

- 离线快速查看一组 AI 股票的因子得分排名
- 把 S&P 500 或恒生指数成分加入自己的观察池做打分
- 教学中演示可解释的多因子打分方法

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9:  AI stocks ranker: score NVIDIA, AMD, Microsoft and other AI names on growth, momentum and valuation from a bundled 
> L13: - Ranks AI-related US names on growth/momentum/valuation
> L14: - Explainable factor scores

## 星数曲线

```mermaid
xychart-beta
    title "vunokfertoas/ai-stocks 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 432
    line [10, 394, 392]
```

2026-12-20 10 → 2026-12-22 392（+382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e2476e4cb935` · [字段定义](../../DATASET.md)*
