# gabrielxcom/ELYSY

⭐ 15 · Python · MIT · 推送 2026-09-09 · [GitHub](https://github.com/gabrielxcom/ELYSY) · [官网](https://gabrielx.com/open-source-mit-ai-tools/) · 个人维护

**给音乐爱好者的本地歌词逐字卡拉OK同步工具**

输入任意歌曲音频与歌词，自动生成逐字同步的 LRC 与 SRT 文件。两种对齐模式：AI 全自动（Demucs 人声分离、WhisperX 词级时间戳、匹配器映射到用户原始歌词）与手动打点加 AI 细化。编辑器支持逐字 ±0.1s/±0.3s 微调（带音频预览）、50 步撤销重做、项目保存与 LRC 导入。导出 5 种格式，全部本地运行，无云端调用。Windows 提供 install.bat 一键安装（含 Python、FFmpeg、CUDA、模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Demucs 人声分离 + WhisperX 词级强制对齐，映射到用户原始歌词
- 手动打点 + AI 窗口内细化词级时间
- 卡拉OK编辑器：逐字微调带音频预览、50 步撤销重做、项目管理
- 导出增强 LRC/SRT、标准 LRC、Premiere SRT、JSON 共 5 种格式

## 适用场景

- 为卡拉OK应用制作逐字高亮的 LRC 文件
- 给 Premiere/CapCut/DaVinci 视频剪辑生成逐字字幕
- 修复或精细化已有的 LRC 歌词文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: Turn any song + its lyrics into perfectly timed, **word-by-word** karaoke files.
> L17: - **AI Auto-Align** — upload → paste lyrics → click. Demucs isolates the vocals,
> L59: # 1. Double-click to install everything (Python, FFmpeg, CUDA, models)

## 星数曲线

```mermaid
xychart-beta
    title "gabrielxcom/ELYSY 星数(近 8 点)"
    x-axis ["2026-10-19", "2026-12-04", "2026-12-05", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 16
    line [3, 10, 11, 12, 13, 14, 15, 15]
```

2026-10-19 3 → 2026-12-26 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3cc354ee993e` · [字段定义](../../DATASET.md)*
