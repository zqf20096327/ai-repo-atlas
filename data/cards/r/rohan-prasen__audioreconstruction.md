# rohan-prasen/audioreconstruction

⭐ 39 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rohan-prasen/audioreconstruction) · [官网](https://audioreconstruction.dev) · 个人维护

**用训练好的模型重建 MP3 丢失细节并输出 FLAC 的 CLI/网页工具**

针对 MP3 有损压缩丢弃的音频细节，使用训练好的 GAN 模型（1D U-Net 生成器 + 多尺度判别器）估算残差并重建，输出 44.1 kHz 立体声 FLAC。提供三种使用路径：pip 安装的 CLI（本地 CPU 运行 ONNX 模型，无需 PyTorch/GPU）、托管网页应用、以及自托管/训练用的完整仓库（FastAPI + React + Modal/Cloud Run 推理服务）。README 如实发布基准数据，说明 128 kbps 输入改进可测、256/320 kbps 收益有限或不成立。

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

- pip 安装 CLI 本地运行 ONNX 模型，单文件/整目录批量转换，无需 GPU 或 PyTorch
- GAN 架构：~28M 参数生成器采用残差连接学习压缩损失差异
- 发布完整 SI-SDR/LSD 基准数据，含明确局限性说明
- 提供浏览器版（无需安装）与可复现的基准/盲听测试构建工具

## 适用场景

- 把旧的低码率 MP3 重建成 FLAC 藏品文件
- 流媒体来源音频的听感细节增强
- 档案级降质录音的恢复尝试
- 本地或云端部署推理服务处理音频文件

## 场景标签

 · 领域:音频处理/深度学习

## 证据(README 行号)

> L12: Pick a track you haven’t played in years. `audioreconstruction` uses a trained model to estimate detail lost during
> L174: |**1. CLI (pip)**|Anyone who wants to run it locally|`pip install audioreconstructor` → runs a downloaded ONNX mod
> L209: A GAN (Generative Adversarial Network) learns to reverse compression artifacts:

## 星数曲线

```mermaid
xychart-beta
    title "rohan-prasen/audioreconstruction 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-12-28 38 → 2027-01-02 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `76a35274761e` · [字段定义](../../DATASET.md)*
