# wq2012/SimpleDER

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wq2012/SimpleDER) · [官网](https://wq2012.github.io/SimpleDER) · 个人维护

**计算说话人日志错误率（DER/JER/WDER）的轻量 Python 库**

仅依赖 numpy 和 scipy 的说话人日志评估指标库：计算 DER（含 Miss/False Alarm/Confusion 分解与最优说话人映射）、JER（按说话人分解）、WDER（词级对齐），支持重叠语音、collar 容忍与 skip_overlap 过滤，提供多录音的语料级评估、NIST RTTM 读写与命令行接口。面向语音处理研究者与工程师，用于评估说话人分离系统输出。实现上通过 scipy 的匈牙利算法求解最优说话人映射。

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

- DER/JER/WDER 三种指标计算，均含最优说话人映射
- 支持重叠语音、collar 容忍与 skip_overlap 过滤
- 语料级评估（corpus_der/corpus_jer/corpus_wder）
- RTTM 文件读写与 python3 -m simpleder 命令行

## 适用场景

- 评估说话人分离系统输出的 DER 分数
- DIHARD 类挑战或论文实验中的 JER 基准计算
- 对 ASR 与说话人日志联合输出做词级 WDER 评估
- 批量读取 RTTM 文件做语料级指标统计

## 场景标签

 · 领域:语音处理/评估工具

## 证据(README 行号)

> L7: This is a lightweight library (depending only on `numpy` and `scipy`) to compute speaker diarization evaluation metr
> L9: * **Diarization Error Rate (DER)** with full component breakdown (`Miss`, `False Alarm`, `Confusion`) and optimal sp

## 星数曲线

```mermaid
xychart-beta
    title "wq2012/SimpleDER 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-24", "2027-01-02"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-12-03 63 → 2027-01-02 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `18b44eeccf02` · [字段定义](../../DATASET.md)*
