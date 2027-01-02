# shivammehta25/Matcha-TTS

⭐ 1,381 · Jupyter Notebook · MIT · 推送 2026-12-26 · [GitHub](https://github.com/shivammehta25/Matcha-TTS) · [官网](https://shivammehta25.github.io/Matcha-TTS/) · 个人维护

**基于条件流匹配的 TTS 模型实现，文本合成语音**

ICASSP 2024 论文的官方代码实现：非自回归神经 TTS，采用条件流匹配（类似 rectified flows）加速基于 ODE 的语音合成，输出为概率采样且内存占用较小。提供 CLI、Gradio 界面与 Jupyter notebook 三种合成入口，预训练模型在首次使用时自动下载；支持自定义数据集训练（含多 GPU）、ONNX 导出与推理，以及从训练模型提取音素级对齐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI / Gradio / Jupyter 三种合成方式，预训练模型自动下载
- ONNX 导出与推理，可将 vocoder 内嵌导出图直接生成 .wav
- 支持自定义数据集训练与多 GPU 训练
- 可从训练模型提取音素级对齐

## 适用场景

- 输入文本生成语音
- 用自己的数据集训练 TTS 模型
- 导出 ONNX 部署推理
- 提取音素对齐用于训练

## 场景标签

`语音合成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L23: > This is the official code implementation of 🍵 Matcha-TTS [ICASSP 2024].
> L25: We propose 🍵 Matcha-TTS, a new approach to non-autoregressive neural TTS, that uses conditional flow matching (simi
> L54: pip install matcha-tts

## 星数曲线

```mermaid
xychart-beta
    title "shivammehta25/Matcha-TTS 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-17", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1374 --> 1382
    line [1375, 1376, 1377, 1378, 1379, 1381, 1381]
```

2026-12-03 1,375 → 2027-01-02 1,381（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `48db7384d98c` · [字段定义](../../DATASET.md)*
