# nagnitin/FedStream

⭐ 3 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/nagnitin/FedStream) · 个人维护

**移动网络吞吐量预测的课程研究项目：对比 21 种预测方法**

四人学生团队的周报式研究仓库：用 135 段爱尔兰 4G 实录数据训练模型，以过去 10 秒下载速度预测未来 5 秒，比较 LSTM、GRU、RNN、Ridge、ARIMA、MLP、1D CNN、TCN 等 21 种方法在 RMSE、单次预测耗时与估算能耗上的表现；另用 Flower 在 Colab 模拟 10 台手机的联邦训练，并用 Pensieve 仿真器测试播放器对预测输入的响应、用模拟器估算训练电耗。作者声明真实手机端测试尚未完成，对卡顿与电池的实际影响仍是开放问题。复现通过 Colab notebook 与本地 Python 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对比 21 种吞吐量预测方法的精度、延迟与估算能耗
- 135 段真实 4G 录音、182,833 个训练窗口，划分防泄漏
- Flower 模拟 10 台手机的联邦学习训练流程
- Ridge 以 55 个参数达到接近 LSTM 的 RMSE 且单次预测约快 8.5 倍

## 适用场景

- 复现移动网络吞吐量预测方法的对比实验
- 在 Colab 上跑联邦学习模拟实验
- 研究视频播放器接收吞吐量预测输入后的行为

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L21: **We trained a model on real mobile recordings that predicts the next five seconds of download speed from the previ
> L103: We used Flower in Google Colab to simulate **10 phones**. Each phone trained a simple linear model on its own gene

## 星数曲线

```mermaid
xychart-beta
    title "nagnitin/FedStream 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `be8377f0ccbe` · [字段定义](../../DATASET.md)*
