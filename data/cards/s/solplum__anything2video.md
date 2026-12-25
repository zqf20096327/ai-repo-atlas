# solplum/anything2video

⭐ 20 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/solplum/anything2video) · 个人维护 · 中文 README

**用 AI Agent 与 Remotion 把故事、网页、PDF、代码仓库做成动画视频**

命令行工具与 Agent 技能组合：将 SKILL.md 加载到支持技能的 AI Agent 后，输入一句话或附上网页、PDF、Markdown、代码仓库，由 Agent 编写脚本与 Film.tsx，用 Remotion 逐镜头编排画面与声音，导出 30 fps 横屏（1920×1080）或竖屏（1080×1920）MP4。提供 8 个视觉世界 25 种风格、旁白配音（Edge TTS/MiniMax/OpenAI/ElevenLabs）、配乐拟音、分镜审查、9 项成片检查与分段增量渲染。示范片本地试看无需 API Key；依赖 Node.js、uv、FFmpeg。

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

- 23 部示范片本地试看，无需 API Key
- 8 个视觉世界、25 种风格（含水墨国风、粒子显影、棱镜展映等）
- 分镜审查（storyboard 审片 --approve）与 9 项成片验收检查
- 只重渲改动段落的增量渲染

## 适用场景

- 把一个故事或文档做成横屏/竖屏动画短片
- 指定黑板等风格做科普原理讲解视频
- 给产品演示配 AI 旁白与配乐并导出 MP4

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **用代码把一个故事、一篇文档或一段产品演示做成动画。** AI Agent 写脚本，用 Remotion 逐镜头编排画面和声音，导出 30 fps 的横屏或竖屏 MP4。
> L47: 将 SKILL.md 加载到支持技能的 AI Agent 后，可以给它一句话，也可以附上网页、PDF、Markdown、GitHub 仓库或本地代码目录。例如，指定黑板风格解释一个原理，或让 Agent 为怪谈挑选画风。

## 星数曲线

```mermaid
xychart-beta
    title "solplum/anything2video 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-18 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `71a40dd83951` · [字段定义](../../DATASET.md)*
