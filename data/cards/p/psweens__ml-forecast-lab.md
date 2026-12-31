# psweens/ml-forecast-lab

⭐ 16 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/psweens/ml-forecast-lab) · [官网](https://www.buymeacoffee.com/psweens) · 个人维护

**为 Home Assistant 传感器做多模型预测基准并发布校准预报**

面向 Home Assistant 进阶用户的应用：接入任意传感器历史数据，在同一交叉验证折上训练并基准测试 33 个预测后端（树模型、循环/卷积网络、Transformer、零样本基础模型、经典统计与基线），按 MAE/RMSE/MASE 复合平均排名给出带 95% bootstrap 置信区间的胜者，用户点击 Promote 后按计划重训并以带 80% conformal 校准区间的伴随传感器形式发布预报回 HA。定位 Pi 5、8 GB 内存、无 GPU 的 ARM64 环境。首次公开版本，尽力维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 33 个预测后端统一交叉验证基准排名（含 95% bootstrap CI）
- Promote 后按计划自动重训并发布为 HA 传感器
- split conformal 校准的 80% 预测区间（滚动残差缓冲）
- 支持 aarch64/amd64/armv7，Pi 5 约 10–15 分钟首次构建

## 适用场景

- 预测家中电表/能耗传感器的未来数值并生成 HA 自动化
- 不写代码地为任意 HA 传感器挑选合适的预测模型
- 在树莓派上本地运行预测，不依赖云服务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Multi-model machine learning forecasting for Home Assistant.**
> L19: A Home Assistant app for HA power users who want to forecast a sensor — not data scientists who want a fresh framew
> L45: ML Forecast Lab trains every enabled forecasting backend on your sensor's history, ranks them on identical cross-va

## 星数曲线

```mermaid
xychart-beta
    title "psweens/ml-forecast-lab 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2572e897192f` · [字段定义](../../DATASET.md)*
