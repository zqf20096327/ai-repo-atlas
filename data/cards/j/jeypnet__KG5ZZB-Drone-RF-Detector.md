# jeypnet/KG5ZZB-Drone-RF-Detector

⭐ 3 · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/jeypnet/KG5ZZB-Drone-RF-Detector) · 个人维护

**给关键设施安保人员：SDR+神经网络被动探测无人机射频信号**

Windows 上的被动无人机射频探测应用：用 RTL-SDR 扫描 902-928 MHz（或 868/433 MHz）频段，在时频谱图中检测突发信号，由 PyTorch 训练、ONNX Runtime CPU 推理的神经网络将每个突发分为 LoRa/FSK/OOK 等五类；结合跳频行为判定与站点基线学习降低误报，并通过蓝牙解码 FAA Remote ID（ASTM F3411）显示无人机与飞手位置。事件以 JSONL/CSV/JSON 导出供 SIEM 集成，支持无硬件演示模式。注意：源码私有，仓库仅含说明、结果与模型卡，许可证限制文本图像复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ONNX Runtime CPU 推理的神经网络将 RF 突发分为五类（测试集准确率 96.4%）
- 跳频行为判定与 2 分钟站点基线学习以减少误报
- 蓝牙解码 FAA Remote ID，雷达图显示无人机与飞手位置
- 内置无硬件演示场景，事件支持 JSONL/CSV/JSON 导出

## 适用场景

- 对关键基础设施周边进行被动无人机射频监测
- 无需发射/干扰的合规探测，事件日志接入 SIEM
- 无 SDR 硬件时用演示模式了解探测流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **Passive drone detection for Windows with a low-cost RTL-SDR: a neural network classifies 900 MHz radio bursts in r
> L11: The app sweeps the 902-928 MHz band (or 868 / 433 MHz), finds every RF burst in the spectrogram, and a small PyTorc
> L25: - **Classifies each burst with a neural network** into five classes:

## 星数曲线

```mermaid
xychart-beta
    title "jeypnet/KG5ZZB-Drone-RF-Detector 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4365557f601f` · [字段定义](../../DATASET.md)*
