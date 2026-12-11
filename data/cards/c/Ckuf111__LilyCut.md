# Ckuf111/LilyCut

⭐ 4 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Ckuf111/LilyCut) · 个人维护 · 中文 README

**本地音乐视频制作台：按小节规划镜头并调用 ComfyUI 生成**

一个本地运行的音乐视频制作工具：分析歌曲的节拍、小节与响度，把歌曲切成与音乐小节对齐的片段，为每个片段选择镜头模板并生成提示词，排队提交到 ComfyUI（配合 MiniMax H3 模型）生成视频，再按帧把片段拼接回原始音轨。支持最多 6 人的乐队角色、歌手口型同步、多 take 择优、渲染队列断点续传、元数据/水印署名，UI 支持 7 种语言。自身不含模型，需外部 ComfyUI 与 GPU。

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

- 按小节对齐的镜头规划（55 种镜头模板，2–5 小节/片段）
- 歌手口型同步：基于人声 stem 判定哪些节拍有演唱
- 渲染队列断点续传，支持 Telegram/Discord 通知
- MP4 元数据、署名卡片与 Meta VideoSeal 隐形水印署名

## 适用场景

- 为自己的歌曲自动生成对齐节拍的音乐视频
- 制作带口型同步的多歌手演唱视频
- 需要在本地离线环境批量生成并拼接视频片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Local music-video studio for ComfyUI + MiniMax H3.** Give it your characters, their instruments, a scene and a son
> L31: - **ComfyUI** with **MiniMax H3** (open weights) and a GPU that can run it. Lily Cut does not include any models.

## 星数曲线

```mermaid
xychart-beta
    title "Ckuf111/LilyCut 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `29b4c5144f21` · [字段定义](../../DATASET.md)*
