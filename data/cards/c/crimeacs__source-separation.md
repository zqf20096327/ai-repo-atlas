# crimeacs/source-separation

⭐ 36 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/crimeacs/source-separation) · 个人维护

**地震台站信号分离与去噪的 PyTorch 模型库**

SEDENOSS 用双路径循环神经网络（DPRNN）将单台站单通道地震记录分解为地震信号与噪声、两个重叠地震或被大地震掩盖的小地震，直接作用于波形，不依赖其他台站。仓库为 2021 年论文模型的 PyTorch 重写版（2026），附 Ridgecrest 余震实测基准，并支持通过 CLI 与 YAML 配置自行训练，模型权重随 release 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单通道波形输入，输出分离后的信号（噪声/重叠地震/掩埋小事件）
- Ridgecrest 实测基准：分离后同一拾取器从 60 增至 112 个编目余震
- 提供三组任务的训练配置与 STEAD 数据基准复现流程
- 声明明确限制：单通道、60 s/100 Hz 本地地震训练、单一区域结果

## 适用场景

- 大地震后短时间内分离被掩盖的余震信号
- 对含噪单台站记录做去噪以提高拾取数量
- 复现或基于自有波形训练地震信号分离模型

## 场景标签

`科研工具` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L3: **Separating and denoising seismic signals with a dual-path recurrent neural network.**
> L13: This repository holds the model of the 2021 paper by Artemii Novoselov, Peter Balazs and Götz Bokelmann,
> L14: rewritten in 2026 for current PyTorch, with a benchmark on real aftershock records.

## 星数曲线

```mermaid
xychart-beta
    title "crimeacs/source-separation 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-20 36 → 2026-12-21 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb51b5a8d6c6` · [字段定义](../../DATASET.md)*
