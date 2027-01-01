# Angel2mp3/AudioAuditor

⭐ 200 · C# · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Angel2mp3/AudioAuditor) · [官网](https://audioauditor.org/) · 个人维护

**面向音乐收藏者的音频质量审计工具，含 AI 生成检测**

运行于 Windows（Linux beta）的音频分析与播放应用：扫描音乐库并输出质量判定（疑似有损转无损 FAKE/REAL/UNKNOWN 等）、削波、MQA、HDCD、频率截止估计、LUFS/动态范围等测量，以及 AI 来源与水印信号证据（Content Credentials、可选本地检测模型、可选 COSMIC API 在线检查）。附带频谱图查看器、内置播放器、10 段参量均衡器与实时可视化。CLI 支持可续扫的批量扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 质量判定：频率截止分析标记疑似有损转无损文件，另有 MDCT 深度转码检查
- AI 证据分项报告：Content Credentials、本地水印检测包、可选 COSMIC API 在线检查
- 可选 AI 生成音乐检测需个人 COSMIC API key，含上传确认与额度/计费机制
- 内置 hi-res 播放器、10 段参量均衡器、空间音频与实时可视化

## 适用场景

- 核对 FLAC 收藏中是否存在有损转无损的假无损文件
- 检查母带的削波、响度与动态范围指标
- 排查库里疑似 AI 生成的曲目并查看分项证据
- 用频谱图对比两份音频文件的差异

## 场景标签

 · 领域:音频工具/媒体分析

## 证据(README 行号)

> L63: **AudioAuditor** is an audio analysis app for Windows, with a desktop beta for Linux, that checks for **suspected l
> L73: - **COSMIC AI detection:** add an optional check for AI-generated music using a personal COSMIC API key, with uploa
> L96: - **AI evidence (beta)** — Content Credentials, decoded watermarks from an optional local detector pack, metadata m

## 星数曲线

```mermaid
xychart-beta
    title "Angel2mp3/AudioAuditor 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2027-01-01"]
    y-axis "stars" 190 --> 201
    line [192, 191, 192, 194, 195, 196, 197, 198, 199, 200, 200]
```

2026-12-03 192 → 2027-01-01 200（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `04b900152dbe` · [字段定义](../../DATASET.md)*
