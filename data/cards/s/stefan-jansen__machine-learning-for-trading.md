# stefan-jansen/machine-learning-for-trading

⭐ 22,276 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/stefan-jansen/machine-learning-for-trading) · [官网](https://ml4trading.io) · 个人维护

**《Machine Learning for Trading》第三版全书配套代码（27章+9案例）**

Stefan Jansen 所著《Machine Learning for Trading》第三版的配套代码仓库：27 个章节与 9 个贯穿全书案例研究，围绕从数据基础设施、策略研究、回测评估到实盘部署与监控的端到端 ML4T 工作流组织，每章一个目录并以 notebook 形式实现。数据层使用 Polars，每章提供可复现 Docker 环境；建模栈包含 PyTorch、LightGBM、Optuna、Plotly。内容覆盖梯度提升、深度时序模型、生成式 AI（SEC 文件 RAG、Graph RAG、多智能体研究系统）、因果 ML、强化学习执行与合成金融数据生成。第二版代码在 second-edition 分支维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.2 天,年发版 5,17 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)

## 能力要点

- 27 章代码 + 9 个跨资产类别案例研究（ETF、加密永续、期权、FX、期货等）
- 每章提供可复现 Docker 环境，数据层迁移至 Polars
- 覆盖 SEC 文件 RAG、Graph RAG 与多智能体研究系统等生成式 AI 章节
- 以证据边界、walk-forward 交叉验证与 Deflated Sharpe Ratio 等工具处理过拟合问题

## 适用场景

- 按章节目录跟着书籍实现量化交易研究流水线
- 复现九大案例研究中的特征、模型与回测流程
- 学习交易策略从研究到实盘部署的 MLOps 实践

## 场景标签

`金融量化` `教程课程` `强化学习` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: The code for *Machine Learning for Trading, 3rd Edition* by
> L8: Stefan Jansen: 27 chapters and nine case studies, rebuilt
> L130: One directory per chapter, each opening with a guide that maps the chapter's sections onto the

## 星数曲线

```mermaid
xychart-beta
    title "stefan-jansen/machine-learning-for-trading 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 21460 --> 22350
    line [21534, 21756, 21776, 21788, 21796, 21808, 21815, 21826, 21840, 21865, 21891, 21907, 21920, 21934, 21960, 22011, 22053, 22079, 22099, 22106, 22118, 22158, 22187, 22210, 22241, 22254, 22276]
```

2026-11-07 21,534 → 2026-12-07 22,276（+742）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e955b3f0ed57` · [字段定义](../../DATASET.md)*
