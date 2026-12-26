# yuriy-mikityuk/remind-eeg

⭐ 10 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yuriy-mikityuk/remind-eeg) · 个人维护

**面向 Muse S Athena 的 REM 门槛式睡眠记忆再激活研究引擎**

基于 Muse S EEG 头环的 n=1 自我实验软件：整夜采集 EEG/IMU/PPG，实时检测 REM，经多重安全门（稳定窗、唤起防护、音量上限、紧急停止）后才播放与睡前谜题绑定的音频线索。附带单被试实验协议：种子随机化的 cued/uncued 谜题分组、晨间盲测与梦报告编码、EDF/BIDS 导出。明确声明非医疗器械、无临床声明；多数精度数据来自单夜且为样本内调参。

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

- 实时管线：BLE 帧→30 秒 epoch→多模态特征→REM 检测→稳定门→线索调度
- 安全门控线索播放：StableRemGate、ArousalGuard、硬性音量上限与紧急停止
- 可训练的个人 REM 分类器（类平衡逻辑回归，版本化 JSON 工件）
- EDF/BIDS 标准导出，可导入 muse-lsl/BrainFlow/Mind Monitor CSV

## 适用场景

- 对定向记忆再激活（TMR）做单被试自我实验
- 整夜记录 EEG 并生成 REM 概率 HTML 报告
- 按盲测协议分析线索对谜题解题率的影响

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: The system records sleep biosignals all night (EEG, IMU, PPG), detects REM in real time, and plays quiet audio cues
> L36: - **Real-time pipeline:** BLE frames → 30-second epochs → multi-modal features → REM detection → stable gate → arou
> L38: - **Trainable personal REM classifier:** class-balanced logistic regression on hand-annotated epochs, saved as a ve

## 星数曲线

```mermaid
xychart-beta
    title "yuriy-mikityuk/remind-eeg 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `51f8ae9a75ea` · [字段定义](../../DATASET.md)*
