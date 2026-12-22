# crimeacs/source-separation

⭐ 36 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/crimeacs/source-separation) · 个人维护

**地震台站信号分离与去噪的双路径 RNN 模型库**

将单个地震台站的波形输入拆分为叠加在一起的信号：地震与噪声、两个重叠地震、或藏在大地震下的小地震，直接作用于波形且无需其他台站。仓库提供 2021 年论文模型在当前 PyTorch 下的重写版，附真实余震记录基准；CLI 支持三种任务的训练配置，模型权重随 v1.0.0 release 发布，含示例 notebook 与 Modal 基准复现脚本。限制：一次处理一个通道、100 Hz 本地地震训练、非流式方法。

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

- 单通道输入直接分离出地震信号与噪声（[n_sources, 6000] 输出）
- 提供 denoise/separate/aftershock 三种任务的训练配置
- 模型权重随 v1.0.0 release 发布，附快速上手 notebook
- Ridgecrest 真实记录基准与 Modal 复现脚本

## 适用场景

- 对单台站地震波形做去噪或重叠事件分离
- 大地震后缩短盲区时间以拾取更多余震
- 在 STEAD 子集上重训地震信号分离模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: SEDENOSS takes one channel of one seismic station and splits it into the signals that were added
> L13: This repository holds the model of the 2021 paper by Artemii Novoselov, Peter Balazs and Götz Bokelmann,

## 星数曲线

```mermaid
xychart-beta
    title "crimeacs/source-separation 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-20 36 → 2026-12-22 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7ad7fa4db849` · [字段定义](../../DATASET.md)*
