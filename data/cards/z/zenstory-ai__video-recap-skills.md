# zenstory-ai/video-recap-skills

⭐ 698 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zenstory-ai/video-recap-skills) · [官网](https://zenstory.ai/zh/video-recap) · 组织维护 · 中文 README

**给编程 Agent 用的视频解说剪辑技能包，导出剪映草稿**

包含 video-recap 与 video-reference 两个技能的插件包：由多模态 Agent 看抽帧拼图拉片、写分镜与旁白，本地 Python 脚本负责切镜、配音测时、混音、包装、质检与成片渲染，并可导出剪映/CapCut 多轨草稿。核心链路只需 Python 3.10+ 与 ffmpeg，零第三方 Python 依赖，默认纯本地运行、无必填 API Key；仅在显式配置云端转写或云端配音时发起外部请求。安装方式覆盖 Claude Code、Antigravity、Codex CLI、OpenCode、OpenClaw。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个自包含技能：通用剪辑解说与参考成片拆解
- 默认纯本地运行：仅 Python 3.10+ 标准库与 ffmpeg，无需 pip install 与必填 API Key
- Markdown 方案文件 + timeline.json 交付契约，单镜头可局部重跑
- 导出原片/解说/BGM/音效/字幕分轨的剪映草稿

## 适用场景

- 把电视剧/电影素材做成一分钟到三分钟的剧情解说成片
- 在剪映或 CapCut 中继续精修 Agent 生成的多轨草稿
- 拆解参考成片的镜头节奏与响度，整理可复用的剪辑笔记

## 场景标签

`语音合成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  面向编程 Agent 的视频剪辑与解说技能包：覆盖拉片看图、叙事剪辑、配音混音、字幕包装、成片质检与剪映草稿导出，支持 Claude Code、Google Antigravity (AGY)、Codex CLI、OpenCode
> L61: - **零第三方 Python 依赖、默认本地运行**：核心链路只需 Python 3.10+ 标准库与 `ffmpeg` / `ffprobe`，无需 `pip install`，也无需必填 API Key；仅在显式配置云端转写

## 星数曲线

```mermaid
xychart-beta
    title "zenstory-ai/video-recap-skills 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 635 --> 700
    line [640, 644, 645, 649, 650, 654, 657, 658, 660, 661, 668, 669, 672, 676, 677, 680, 687, 689, 690, 692, 695, 695]
```

2026-11-19 640 → 2026-12-18 695（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ef472121d181` · [字段定义](../../DATASET.md)*
