# Aaronstanley78/StemsForge

⭐ 7 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Aaronstanley78/StemsForge) · 个人维护

**音乐人/音频爱好者的 AI 人声乐器分轨提取与多轨混音工具**

便携式音频分轨工作台：从音频文件、视频或 YouTube 链接分离出人声、鼓、贝斯、吉他、钢琴等音轨。内置 5 个 AI 分离模型（HTDemucs 4/6 轨、BS-Roformer 两款、MVSep Mega 53 轨），支持放入自定义 .ckpt 模型；附带多轨播放器（波形、静音/独奏、A/B 对比）与导出（MP3/WAV/FLAC/M4A/RAR）。全平台免安装，数据集中存于 StemsForge_Data 目录，首次使用模型自动下载。RAR 打包导出需自行安装 rar 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个内置分离模型并支持放入自定义 .ckpt+.yaml 模型
- YouTube 链接直接下载并分离音频
- 多轨播放器：逐轨波形、音量、静音/独奏、A/B 对比、循环
- NVIDIA CUDA 与 Apple Metal (M1→M4) 加速

## 适用场景

- 把歌曲拆成人声和伴奏用于翻唱或混音
- 从演唱会视频或 YouTube 链接提取分轨
- 逐轨调节音量做自定义混音后导出

## 场景标签

 · 领域:音频处理/音乐工具

## 证据(README 行号)

> L5: **Portable AI stem separation studio with a built-in multitrack player**
> L22: |**5 AI models**|HTDemucs 4 & 6 stems, BS-Roformer vocals/instrumental, BS-Roformer male/female, MVSep Mega 53 stem
> L29: |**Acceleration**|NVIDIA CUDA (Windows / Linux) and Apple Metal (M1 → M4 Macs)|

## 星数曲线

```mermaid
xychart-beta
    title "Aaronstanley78/StemsForge 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-10 7 → 2026-12-12 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f6ac19f825cf` · [字段定义](../../DATASET.md)*
