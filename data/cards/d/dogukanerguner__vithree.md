# dogukanerguner/vithree

⭐ 17 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dogukanerguner/vithree) · [官网](https://dogukanerguner.github.io/vithree/) · 个人维护 · 中文 README

**用 three.js 代码逐帧渲染成 mp4 的 3D 视频工具**

vithree 把 three.js 场景作为视频合成单元，从 WebGL 帧序列渲染为带声音的 mp4：内置卡通角色、口型同步、字幕、音效与配乐的 screenplay（JSON schema），也可直接写代码调用 createCharacter/createSet/createCity 等公开组件。渲染确定于帧号，无需素材文件。配套 studio 时间线编辑器、`render --changed` 增量渲染，以及 AGENTS.md 与 Claude Code skill，供编码 agent 生成并自检剧本。要求 Node 20+、PATH 上的 ffmpeg 与 Chrome/Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- screenplay 为带 schema 与步骤级错误提示的纯 JSON 数据，可手写或由语言模型生成
- 内置卡通演员、口型同步、字幕、音效与配乐，一次输出 mp4
- studio 时间线：可拖拽步骤与角色、帧级快捷键、浏览器内 JSON 编辑
- 程序化场景（城市/山水）与 glTF 骨骼动画确定性渲染，无外部素材

## 适用场景

- 用代码生成卡通短片、动画故事书
- 给产品/应用制作宣传与社交媒体视频模板
- 让 AI 编码代理按 AGENTS.md 写剧本、看静帧并自行修正后渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  Code-driven, frame-accurate 3D video — cartoons, motion graphics, promos — rendered straight from WebGL to mp4, wit
> L52: A screenplay is plain data with a JSON schema and error messages that name the step that is wrong,
> L125: The script is plain data, so it can be written by hand, generated, or produced by a language model.

## 星数曲线

```mermaid
xychart-beta
    title "dogukanerguner/vithree 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 18
    line [7, 10, 13, 14, 15, 17, 17]
```

2026-12-24 7 → 2026-12-31 17（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `98acf6de8c49` · [字段定义](../../DATASET.md)*
