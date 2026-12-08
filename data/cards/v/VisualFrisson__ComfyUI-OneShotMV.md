# VisualFrisson/ComfyUI-OneShotMV

⭐ 35 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/VisualFrisson/ComfyUI-OneShotMV) · 个人维护

**给音乐人和创作者：一首歌加一句话生成本地口型音乐视频**

以 ComfyUI 自定义节点与内嵌 Studio 应用的形式运行：输入一首歌曲与一句世界观描述，自动分析歌曲节拍与能量段落、生成角色与分镜计划、绘制演唱者肖像，并用 LTX-2.3 逐镜头生成对口型的视频片段，经 SyncNet 评分的重拍检查后自动剪辑，输出 MP4、EDL 与 Final Cut Pro XML。提供 Studio、ComfyUI 工作流与 Comfy SDK 三种使用方式；支持 Single Artist 模式用用户照片驱动演唱者，可导入自己的图片与导出 Premiere/DaVinci 工程文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种运行方式（Studio 应用 / ComfyUI 工作流 / SDK 脚本）驱动同一套节点
- LTX-2.3 音频到视频生成口型片段，SyncNet 评分触发重拍
- 按歌曲能量自动剪辑并支持音频反应特效与调色后期，无需重渲染
- 提供 demo 模式（?demo）可零渲染浏览全部界面

## 适用场景

- 为自己的歌曲快速生成本地渲染的口型 MV
- 在 ComfyUI 工作流中定制分镜与重拍策略
- 导出 EDL/XML 到 Premiere Pro 或 DaVinci 做精剪

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Give OneShot MV a song and one line about the world it lives in. It listens to the song, invents a cast for that wor
> L57: |The Studio (recommended)|Everyone|An app inside ComfyUI: the brief, the plan, live rendering, the result, post pro
> L58: |The ComfyUI workflow|People who build in ComfyUI|The Director node: a song, a World and the same settings the Stud

## 星数曲线

```mermaid
xychart-beta
    title "VisualFrisson/ComfyUI-OneShotMV 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 38
    line [5, 7, 15, 20, 21, 22, 24, 25, 27, 29, 31, 32, 34, 35, 35]
```

2026-11-08 5 → 2026-12-08 35（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f71921b2b0eb` · [字段定义](../../DATASET.md)*
