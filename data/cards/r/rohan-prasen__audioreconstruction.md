# rohan-prasen/audioreconstruction

⭐ 38 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rohan-prasen/audioreconstruction) · [官网](https://audioreconstruction.dev) · 个人维护

**用训练模型估计 MP3 丢失细节并输出 FLAC 的音频修复 CLI**

audioreconstruction 提供三种使用方式：PyPI 包 audioreconstructor 在本地 CPU 运行下载的 ONNX 模型，无需 GPU 与 PyTorch；托管的 React 网页应用可直接上传 MP3 下载 FLAC；开发者可克隆仓库运行 FastAPI + React 栈或训练模型。模型为 1D U-Net 生成器（约 28M 参数）加多尺度判别器的 GAN，采用残差连接学习有损/无损差值。README 附基准表：保真度指标上输出未超过原始 MP3，128 kbps 下补充 16–20 kHz 能量。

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

- CLI 单文件/整目录（递归）转换，输出立体声 44.1 kHz FLAC
- setup 命令从 GitHub Release 下载 ONNX 模型并做 SHA-256 校验缓存
- 公开 SI-SDR/LSD 基准数据与可复现的评测脚本及 ABX 盲听测试生成器
- 托管网页应用无需安装即可使用

## 适用场景

- 把低码率 MP3 重建为 FLAC 后对比试听
- 流媒体音频质量处理
- 对降质录音做存档修复尝试

## 场景标签

 · 领域:音频处理/深度学习

## 证据(README 行号)

> L12: Pick a track you haven’t played in years. `audioreconstruction` uses a trained model to estimate detail lost during
> L134: |**1. CLI (pip)**|Anyone who wants to run it locally|`pip install audioreconstructor` → runs a downloaded ONNX mod

## 星数曲线

```mermaid
xychart-beta
    title "rohan-prasen/audioreconstruction 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-28 38 → 2026-12-29 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e4e49522747` · [字段定义](../../DATASET.md)*
