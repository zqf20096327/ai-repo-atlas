# mamad8c/ComfyUI-MAGI2-Mamad

⭐ 38 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · [官网](https://mamad8c.github.io/ComfyUI-MAGI2-Mamad/) · 个人维护

**在 ComfyUI 中本地运行 MAGI-2 生成带声音视频的节点包**

一组 ComfyUI 自定义节点，将 Sand.ai 的 MAGI-2 文生视频模型接入 ComfyUI 工作流，可生成最长 30 秒、带声音的视频，支持自定义人物参考、图片起始/结束帧、多场景拼接、续写与片段修复。核心机制包括：模型权重留在 SSD 上按步读取、按步骤选择 1/2/4-bit 量化专家、自动显存/内存规划与分片计算。要求 NVIDIA RTX 30/40/50 或同期工作站卡（8 GB 以上）、32 GB 内存或更少、140–340 GB NVMe 空间，仅限非商业使用，输出不得用于训练其他模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 24 GB 卡即可运行 MAGI-2 文生视频（含声音）
- 按步骤动态选择 1/2/4-bit 量化专家以控制显存占用
- 提供 Windows 安装脚本与 Linux 一键安装器，支持断点续传下载
- 附各档显存的耗时表与多套工作流模板

## 适用场景

- 在本地 PC 上用文字描述生成带声音的短视频
- 用自己的照片或参考人物生成视频片段
- 对已生成片段做续写、局部修复或换配音

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Write what happens, and get a video with sound: up to 30 seconds in one go, with your own people and voices. These C
> L17: - An RTX 30, 40 or 50, or a workstation card of these generations, with 8 GB or more, and NVIDIA driver 580 or newe

## 星数曲线

```mermaid
xychart-beta
    title "mamad8c/ComfyUI-MAGI2-Mamad 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 32
    line [13, 31, 31]
```

2026-12-31 13 → 2027-01-02 31（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0cbb3cd20f22` · [字段定义](../../DATASET.md)*
