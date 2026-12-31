# xiaoming6680/xm-video-engine

⭐ 32 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/xiaoming6680/xm-video-engine) · 个人维护 · 中文 README

**给 AI Agent 一首歌，让引擎做成一支 MV**

一个由 AI Agent 驱动的音乐视频制作引擎：Agent 按一行一个镜头的格式写镜头表，引擎负责音乐分析（人声与四轨分离、节拍/鼓点/逐词歌词对齐）、按场景给立绘打光、文字排版动画、three.js/WebGL2 渲染与交付前检查。流程分听歌、定方向、先做一幕、铺开、精修、交付六步，人通过听歌确认页与审片页两个网页介入并留下意见。需 Python 3.10+、ffmpeg、bun，用 Claude Code/Codex 等可读文件跑命令的 Agent 接入，GPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行一镜头的镜头表，对应打光、空气、成像、字幕的分层渲染
- 音乐分析：分轨、节拍/鼓点检测、中日韩英逐词歌词对齐，配听歌确认网页
- 审片网页支持框选写意见、只看改动片段、新旧对照与版本回退
- 生图接口多家可换：Seedream、千问图像、可灵、ComfyUI 等，清单式配置

## 适用场景

- 给一首歌快速产出可发布的 MV 成片
- 音乐人与视频作者用镜头表微调打光、转场和字卡
- 通过听歌确认页校准节拍与歌词对齐
- 在审片页对成片逐段提意见让 Agent 精修

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **给一首歌，让 AI Agent 做成一支 MV。**
> L6: Agent 写一张镜头表，引擎负责听歌、打光、排字、出片，把片子拿给你审。
> L62: |Claude Code、Codex、Cursor、GitHub Copilot、OpenCode|打开仓库或项目文件夹，自动读说明|

## 星数曲线

```mermaid
xychart-beta
    title "xiaoming6680/xm-video-engine 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-27", "2026-12-31"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-01 31 → 2026-12-31 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `97e59ceaeb1b` · [字段定义](../../DATASET.md)*
