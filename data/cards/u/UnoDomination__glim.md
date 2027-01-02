# UnoDomination/glim

⭐ 6 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/UnoDomination/glim) · 个人维护

**运行在 BUSY Bar 硬件上的本地 LLM 桌面宠物**

面向 BUSY Bar 桌面硬件的像素风电子宠物应用，内置一个 137,729 权重（2 层、4 头、64 维、约 5bit/权重、1,096 词表）的 transformer 模型，完全在设备端推理，约 0.7 秒/词。功能包括 48 话题对话、逐词共写、20 个问题、专注计时、习惯打卡、情绪签到等。通过把权重矩阵每列打包为单个 BigInt 实现 512 KiB 内存下的乘法加速。仅限该硬件，非通用软件。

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

- 137,729 权重 transformer 完全在设备端推理，离线可用、无账号无 API key
- BigInt 列打包技巧在 JerryScript/512 KiB 内存环境实现推理
- 训练语料由生成器从手写话题拼装，限定 48 话题与 35 个时刻
- 含 7 个离线小游戏、习惯追踪与 14 天情绪签到

## 适用场景

- 在 BUSY Bar 上养一只离线对话桌面宠物
- 无云端隐私顾虑的设备端 LLM 玩具体验
- 用专注计时与习惯打卡辅助日常工作

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: ### A desk pet with a local LLM. It runs on the BUSY Bar itself, not in the cloud.
> L10: ## A local LLM, 100% on the device
> L206: The model is a transformer with 137,729 weights: 2 layers, 4 heads, 64 dimensions, about 5 bits to a weight, 1,096

## 星数曲线

```mermaid
xychart-beta
    title "UnoDomination/glim 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-23 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f51d5ae29970` · [字段定义](../../DATASET.md)*
