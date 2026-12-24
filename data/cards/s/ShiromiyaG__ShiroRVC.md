# ShiromiyaG/ShiroRVC

⭐ 10 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ShiromiyaG/ShiroRVC) · [官网](https://discord.com/invite/tAdPHFAbud) · 个人维护

**基于修正流的声音转换工具：语音与歌声换声**

Applio 的声音转换分支，围绕修正流（rectified-flow）语音模型构建：保留原始演唱/说话的旋律、时序与情感，先渲染目标声音的梅尔频谱，再由独立神经声码器转为音频，经典 RVC 管线并存。提供桌面应用、Gradio 浏览器界面与命令行三种入口，共享同一模型目录；支持从少量单人录音微调训练声音模型、多 GPU DDP 训练、TensorBoard 监控与模型捆绑导出。安装脚本构建独立环境，模型首启自动下载，需约 14 GB 磁盘空间；CUDA 版本需 NVIDIA 驱动 580+。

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

- 修正流模型与声码器解耦：一个声码器渲染所有声音模型，无需按声音重训
- 支持 32/40/44.1/48 kHz 采样率与 MeanFlow 低延迟采样（1-2 步）
- 神经 VAD 自动切分训练音频，多 GPU DDP 训练与 fp32/fp16/bf16 精度
- 推理提供音高/共振峰移动、speaker guidance、检索索引与静音门控

## 适用场景

- 把一段说话或演唱转换成另一个人的声音
- 用几十分钟干净录音微调训练专属声音模型
- 在多 GPU 上批量训练并监控训练曲线与音频预览

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: ShiroRVC is a voice conversion fork of Applio
> L6: built around a **rectified-flow** voice model: it keeps the melody, timing and
> L24: - **A flow model** turns content, pitch, loudness, breathiness and speaker into

## 星数曲线

```mermaid
xychart-beta
    title "ShiromiyaG/ShiroRVC 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `386f36aaa152` · [字段定义](../../DATASET.md)*
