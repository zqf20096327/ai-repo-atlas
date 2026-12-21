# solplum/anything2video

⭐ 18 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/solplum/anything2video) · 个人维护 · 中文 README

**给创作者和开发者：用 AI Agent 把故事/网页/PDF 编排成动画视频**

一个基于 Remotion 的程序化视频生成工具：用户将 SKILL.md 加载到支持技能的 AI Agent，输入故事、网页、PDF、Markdown 或代码仓库，Agent 按题材写脚本并逐镜头编排画面与配音，导出 30fps 横屏或竖屏 MP4 与 SRT 字幕。提供 8 个视觉世界 23 种风格组件、分镜审核、9 项成片检查、按段落增量重渲。试看示范片无需 API Key，正式制作需准备 FFmpeg、Node.js 和 uv。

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

- AI Agent 编排镜头，Remotion 渲染 30fps 横屏/竖屏 MP4
- 8 个视觉世界、23 种风格组件（黑板、水墨、皮影、粒子显影等）
- 渲染前分镜审核与成片 9 项自动检查（音画同步、响度、字幕可读性等）
- 按段落增量重渲，支持 SHA-256 跨版本复验

## 适用场景

- 把一个故事或怪谈做成横屏/竖屏动画短片
- 为产品演示挑选风格并生成口播视频
- 为科普内容选择黑板、线稿等风格做原理讲解
- 为旧片改动段落做增量重渲并复验一致性

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **用代码把一个故事、一篇文档或一段产品演示做成动画。** AI Agent 写脚本，用 Remotion 逐镜头编排画面和声音，导出 30 fps 的横屏或竖屏 MP4。
> L47: 将 SKILL.md 加载到支持技能的 AI Agent 后，可以给它一句话，也可以附上网页、PDF、Markdown、GitHub 仓库或本地代码目录。例如，指定黑板风格解释一个原理，或让 Agent 为怪谈挑选画风。

## 星数曲线

```mermaid
xychart-beta
    title "solplum/anything2video 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-18 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `81de888baf0e` · [字段定义](../../DATASET.md)*
