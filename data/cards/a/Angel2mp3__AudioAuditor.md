# Angel2mp3/AudioAuditor

⭐ 198 · C# · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Angel2mp3/AudioAuditor) · [官网](https://audioauditor.org/) · 个人维护

**检测无损音质与AI生成痕迹的音频分析工具**

面向 Windows 的桌面音频分析应用（Linux 桌面 Beta、跨平台 CLI），扫描音频库并给出结果：疑似有损转无损转码、削波、MQA 编码、频率截止估计、BPM/响度/动态范围等测量，以及 AI 溯源与水印信号检查（部分为可选、beta、需额外工具或 API key）。附带主题化播放器、10 段均衡器、空间音频、频谱图查看器与实时可视化，提供批量编辑、格式转换与报告导出。扫描按耗时分级，支持缓存与跳过慢项。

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

- 频率截止分析与可选 MDCT 深度转码检查，输出 REAL/FAKE/UNKNOWN/OPTIMIZED/CORRUPTED 判定
- AI 证据检查：Content Credentials、本地水印检测包、元数据标记、实验性声学检查与 opt-in 在线服务（COSMIC API）
- 内置播放器：10 段参量均衡器、空间音频、同步歌词、64 频段可视化器
- Windows 安装包 + Linux AppImage/.deb/.tar.xz + Windows/Linux CLI

## 适用场景

- 核验 FLAC 收藏是否存在有损转无损的假无损文件
- 检查母带是否被 AI 生成或带有水印/溯源信号
- 用频谱图对比两份音频文件的差异
- 批量整理音乐库标签并转换格式

## 场景标签

 · 领域:音频/多媒体工具

## 证据(README 行号)

> L64: **AudioAuditor** is an audio analysis app for Windows, with a desktop beta for Linux, that checks for **suspected l
> L74: - **COSMIC AI detection:** add an optional check for AI-generated music using a personal COSMIC API key, with uploa
> L95: - **AI evidence (beta)** — Content Credentials, decoded watermarks from an optional local detector pack, metadata m

## 星数曲线

```mermaid
xychart-beta
    title "Angel2mp3/AudioAuditor 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 185 --> 199
    line [186, 187, 188, 190, 191, 192, 191, 192, 194, 195, 196, 197, 198, 198]
```

2026-11-22 186 → 2026-12-21 198（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `43c63f04d5ba` · [字段定义](../../DATASET.md)*
