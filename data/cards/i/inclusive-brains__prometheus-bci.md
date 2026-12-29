# inclusive-brains/prometheus-bci

⭐ 16 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/inclusive-brains/prometheus-bci) · 组织维护

**面向神经科学/BCI 的实时多模态数据采集分析平台**

基于 Timeflux 的脑机接口应用平台，采集 EEG、PPG、ECG 与摄像头信号，实时计算压力、注意力等指标，并将心理命令、眨眼、面部表情与 SSVEP/c-VEP 视觉诱发电位转化为控制动作，支持外骨骼与机械臂控制。提供离线实验室模式，导入 EDF/FIF 等录制文件生成报告并对比解码器。默认使用随机数据可在无硬件下运行。通过 Makefile/conda 或 Docker 部署；Docker 硬件透传仅限 Linux，macOS/Windows 需原生安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态采集：EEG/PPG/ECG/面部表情，支持 Emotiv、OpenBCI、BITalino、EmotiBit
- 实时将心理命令、眨眼、面部表情与 SSVEP/c-VEP 转化为动作
- 外骨骼/机械臂控制，服务运动受限用户（奥运火炬项目起源）
- 离线实验室：导入 EDF/BDF/BrainVision/EEGLAB/FIF 生成报告与解码器基准

## 适用场景

- 用 EEG 头环和摄像头搭建实时 BCI 会话
- 为运动障碍用户接入面部表情控制机械臂
- 离线导入 EEG 录制做信号质量与解码器对比
- 无头环时用模拟数据测试与开发流程

## 场景标签

 · 领域:神经科技/辅助技术

## 证据(README 行号)

> L11: Prometheus BCI is an advanced platform for the collection and analysis of multimodal data, designed to support appl
> L15: - **Online**, in real time: the application reads a headset, a heart sensor and a camera, computes metrics as the s
> L59:  *Multimodal metrics, N-back cognitive tasks, mental command classification (Riemannian geometry, CSP and non-linea

## 星数曲线

```mermaid
xychart-beta
    title "inclusive-brains/prometheus-bci 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-21", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `4027c1b163d7` · [字段定义](../../DATASET.md)*
