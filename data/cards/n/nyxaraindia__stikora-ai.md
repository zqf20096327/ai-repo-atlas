# nyxaraindia/stikora-ai

⭐ 3 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nyxaraindia/stikora-ai) · [官网](https://nyxaraindia.github.io/NYXARA-INDIA/) · 个人维护

**AI agent 火柴人视频制作技能：脚本、分镜到 MP4 一条龙**

以 SKILL.md 格式发布的 agent 技能，附 Python 渲染引擎。模型只写纯文本 story.stk 并执行一条命令，引擎程序化渲染火柴人视频：自定义角色、生成背景、镜头运动、语音、口型同步、音效、音乐、字幕，输出最长 10 分钟的 MP4。无需付费视频 API，可离线运行；语音与部分平台路径标注为按规范编写但未在构建沙盒中运行。支持 npm/pip 安装与手动拷贝到多款 agent 的技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 只需写文本文件并运行一条命令即可产出视频
- 程序化 2D 渲染器，角色形象 100% 一致（非生成式/写实）
- 语音回退链：edge-tts/espeak-ng/piper 可选，默认内置音效
- 提供 doctor/lint/sheet/quick 等子命令的工作流

## 适用场景

- 让 opencode/Claude Code 等 agent 根据故事点子生成火柴人短视频
- 离线无付费 API 地批量制作科普或讲故事视频
- 先生成多版剧本再择优渲染的分镜创作流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L11: The model never draws, never writes code, never makes images. It writes plain text (`story.stk`) and runs one comma
> L18: npx stikora-ai install --setup          # opencode + claude + ~/.agents (Codex & others), then venv + deps

## 星数曲线

```mermaid
xychart-beta
    title "nyxaraindia/stikora-ai 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `86df54b4c57a` · [字段定义](../../DATASET.md)*
