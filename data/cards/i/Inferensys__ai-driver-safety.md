# Inferensys/ai-driver-safety

⭐ 84 · Python · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/Inferensys/ai-driver-safety) · 组织维护

**车载座舱视觉的驾驶员状态监测：输出逐帧风险时间线**

面向辅助/自动驾驶座舱的开源驾驶员监测系统，读取驾驶员摄像头视频，检测眼睑闭合、打哈欠、疲劳、分心与手机使用，输出事件 JSON、CSV、注释 MP4 与 HTML 报告。核心为自研视频模型 Bulwark（基于 Meta V-JEPA 2.1 编码器加 LoRA，在四个驾驶员数据集上微调）与 MediaPipe 面部关键点、ONNX YOLO11s 手机检测融合的 risk-fusion-v1 评分器（noisy-OR 融合、时间门控）。代码 Apache-2.0，权重仅限非商业研究；仅限研究与演示用途，非认证车载安全软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bulwark 视频模型一次网络前向输出眼睑闭合、PERCLOS、眨眼、哈欠、手机使用、进食等状态
- 支持本地视频文件分析与 webcam 实时模式，并输出注释 MP4/事件 JSON/CSV/HTML 报告
- noisy-OR 证据融合与跨信号加权（如疲劳+闭眼、视觉疲劳+车辆遥测）的可解释风险评分
- 提供 CPU 版 ONNX 小模型 Bulwark-E1 与 CLI、Python API 两种调用方式

## 适用场景

- 从行车记录仪或舱内摄像头视频中生成驾驶员疲劳与分心事件时间线
- 实时接入 webcam 检测眼睑闭合与手机使用并触发提醒
- 驾驶员状态识别相关的学术研究与算法复现

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: We present a **driver monitoring system** for assisted and autonomous vehicle cabins. It turns cabin video into a f
> L14: ## Bulwark: a custom video model trained for driver monitoring
> L141: 1. **Vision evidence**: MediaPipe landmarks produce eye aspect ratio, mouth aspect ratio, head offset, face presen

## 星数曲线

```mermaid
xychart-beta
    title "Inferensys/ai-driver-safety 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 78 --> 85
    line [80, 81, 82, 79, 83, 84, 84]
```

2026-10-27 80 → 2026-11-29 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bcdb6a593399` · [字段定义](../../DATASET.md)*
