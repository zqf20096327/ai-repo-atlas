# quantylab/rltrader

⭐ 364 · Jupyter Notebook · MIT · 推送 2026-07-25 · [GitHub](https://github.com/quantylab/rltrader) · [官网](https://quantylab.com/) · 个人维护

**强化学习股票投资模拟程序的书籍配套代码（韩文）**

韩文教材《利用 Python 深度学习/强化学习进行股票投资》配套仓库，实现 RLTrader：用强化学习（a2c 等方法）与 DNN/LSTM 等网络对股票数据进行训练，输出投资模拟结果。支持 TensorFlow/Keras 与 PyTorch 双后端，训练数据从作者运营的 Naver 카페（quantylab）下载，提供 v1-v4 版本科目与市场特征数据。以命令行方式运行（main.py），也可作为模块导入。README 为韩文，含环境配置与故障排查说明。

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

- 强化学习（a2c 等方法）训练股票投资策略并模拟
- 支持 TensorFlow/Keras 与 PyTorch 双后端
- v3/v4 学习数据包含技术指标、均线比与市场数据特征
- 命令行训练/导入模块两种运行方式

## 适用场景

- 跟随书籍学习强化学习在股票投资中的应用
- 训练并自定义强化学习股票投资系统
- 获取韩股科目与市场数据构建训练集

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L13: - 주식투자에 강화학습을 적용하는 법
> L14: - 강화학습 기반의 주식투자 시스템 개발
> L16: - 강화학습으로 주식 데이터를 학습하는 법

## 星数曲线

```mermaid
xychart-beta
    title "quantylab/rltrader 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-25"]
    y-axis "stars" 363 --> 366
    line [365, 364, 364]
```

2026-11-26 365 → 2026-12-25 364（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-22 · 置信度 high · 依据 README sha `c2fb82ac2f4c` · [字段定义](../../DATASET.md)*
