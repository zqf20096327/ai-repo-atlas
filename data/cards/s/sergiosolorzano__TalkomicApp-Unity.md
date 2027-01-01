# sergiosolorzano/TalkomicApp-Unity

⭐ 27 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sergiosolorzano/TalkomicApp-Unity) · [官网](https://tapgaze.com/blog/podcast-to-image-slider/) · 个人维护

**用 AI 模型为播客音频生成转录文本与情境配图的 Unity 原型**

Unity 原型项目，将三个 AI 模型组合处理播客音频：本地通过 OnnxRuntime 运行 Whisper-Tiny 转录与 U-Net 架构的 Stable Diffusion 生图，ChatGPT 经 API 远程调用生成与转录文本对应的图像描述；可选 Real-ESRGAN 将 512×512 图像增强至 2048×2048。面向播客发布场景提供视觉内容，作者定位为概念验证，音频需手动录入分段列表，ChatGPT 需自备凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Whisper-Tiny 本地转录，音频按最长 30 秒分块处理
- U-Net 架构 Stable Diffusion 本地生成情境图像
- ChatGPT API 生成图像描述，支持自定义前后置提示词与词数限制
- OnnxRuntime 驱动模型，支持 Windows 构建

## 适用场景

- 为播客视频平台生成与内容对应的配图
- 在 Unity 中学习 OnnxRuntime 运行 AI 模型
- 用 Real-ESRGAN 提升生成图像分辨率

## 场景标签

`图像生成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L8: We propose asking a trio of AI models, bundled in a Unity project, to transcribe the audio to text and generate cont
> L13: We run two of the AI models locally, Whisper-Tiny and stable diffusion in U-Net architecture; we access a third, Ch
> L66: * The AI models in the Unity project of this repo are powered by Microsoft's cross-platform OnnxRuntime.

## 星数曲线

```mermaid
xychart-beta
    title "sergiosolorzano/TalkomicApp-Unity 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-31 27 → 2027-01-01 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5952d93ec040` · [字段定义](../../DATASET.md)*
