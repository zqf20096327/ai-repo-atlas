# solplum/anything2video

⭐ 20 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/solplum/anything2video) · 个人维护 · 中文 README

**把故事、网页、PDF、代码仓库做成动画视频的 AI Agent 技能**

以 Agent 技能（SKILL.md）形式交付的视频生成工具：将网页、PDF、Markdown、GitHub 仓库或本地代码目录交给 AI Agent 后，Agent 编写脚本并按风格组件用 Remotion 逐镜头编排画面与声音，经分镜审核、9 项验收检查后导出 16:9 1080p MP4 及字幕、海报、报告。提供 8 个视觉世界共 25 种风格、23 部免 API Key 的本地示范片，支持 Edge TTS/MiniMax 等配音、按情绪选曲配乐、分镜审核与改动段落增量重渲。制作新片需 Node.js、FFmpeg/ffprobe 与 uv 环境。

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

- AI Agent 编排镜头，Remotion 导出 1920×1080 30fps MP4
- 8 个视觉世界 25 种风格，23 部示范片免 API Key 本地试看
- 分镜审核（storyboard + --approve）与 9 项成片验收检查
- 支持按段落增量重渲与跨版本 SHA-256 复验

## 适用场景

- 把一篇技术文档或 GitHub 仓库做成讲解动画
- 给故事或怪谈配水墨、皮影等特定画风生成短片
- 批量产出带配音字幕的产品演示视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **用代码把一个故事、一篇文档或一段产品演示做成动画。** AI Agent 写脚本，用 Remotion 逐镜头编排画面和声音，导出 16:9（1920 × 1080）30 fps 的高清 MP4。
> L46: 将 SKILL.md 加载到支持技能的 AI Agent 后，可以给它一句话，也可以附上网页、PDF、Markdown、GitHub 仓库或本地代码目录。例如，指定黑板风格解释一个原理，或让 Agent 为怪谈挑选画风。

## 星数曲线

```mermaid
xychart-beta
    title "solplum/anything2video 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-18 18 → 2026-12-27 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a9eef39e1c0` · [字段定义](../../DATASET.md)*
