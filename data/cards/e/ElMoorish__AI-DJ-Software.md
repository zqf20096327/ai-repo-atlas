# ElMoorish/AI-DJ-Software

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ElMoorish/AI-DJ-Software) · [官网](https://www.moorish.dev) · 个人维护

**面向 DJ 的离线桌面 AI 混音应用：分析曲库并生成整套混音**

基于 Electron/React/PyTorch 的 Windows 桌面 DJ 应用。分析阶段读取每首曲目的节拍网格、调性、能量、歌曲结构并放置 8 个热标；选曲编排按 Camelot 调性和谐、BPM 步进与能量弧线打分组套；渲染时用 Rubber Band 拉伸、Demucs 做人声分离实现不撞人声的过渡，输出 WAV/MP3/FLAC 与 cue 表。也可双甲板 Auto Mix 现场播放。安装包内置 Python 分析引擎、FFmpeg 与 Demucs 模型，无需 GPU；从源码构建需 Node.js 20 与 Python 3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每曲自动分析节拍网格、Camelot 调性、能量与 8 个热标
- Demucs 人声分离驱动的人声安全过渡（auto/vocal swap/EQ/echo 模式）
- 可导出 Serato Markers2 标签与 Rekordbox XML/M3U/CSV
- 100% 本地运行，音频不上传

## 适用场景

- 从本地曲库按流派、时长、BPM 范围自动生成并渲染整段 DJ 混音
- 现场双甲板 Auto Mix 播放
- 把 BPM/调性/热标写入标签后导入其他 DJ 软件

## 场景标签

 · 领域:音频/音乐工具

## 证据(README 行号)

> L5: **A desktop DJ app that analyses your music library, builds sets, and renders finished DJ mixes on your own computer
> L18: AI DJ reads the beat grid, key, energy and structure of every track in your library, places hot cues where a DJ wou
> L20: Everything runs locally. Analysis, vocal separation and rendering happen on your machine, and no audio is uploaded 

## 星数曲线

```mermaid
xychart-beta
    title "ElMoorish/AI-DJ-Software 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `0415b0650c72` · [字段定义](../../DATASET.md)*
