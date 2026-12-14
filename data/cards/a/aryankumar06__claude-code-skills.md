# aryankumar06/claude-code-skills

⭐ 16 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/aryankumar06/claude-code-skills) · 个人维护

**给 AI 编码代理用的模块化技能合集（去 AI slop/动图/转写/测试生成）**

面向 Claude Code、Codex 及兼容编码代理的模块化技能集合，每个技能独立成目录，含 SKILL.md、README.md 与渐进披露的 references/ 或 scripts/。收录 4 个技能：kill-ai-slop（移除网页/移动 UI/文案中的 AI slop）、motion-graphics（经 Pillow 与 FFmpeg 生成视频与逐帧动画）、audio-transcription（本地 MP3/WAV/M4A 转写并生成 SRT 字幕）、test-case-generator（分析代码库生成单测/集成/边界用例）。可通过 Skills CLI 安装全部或单个模块，技能目录名须与 SKILL.md frontmatter 的 name 一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个模块化技能，每个含自包含 SKILL.md 与参考材料
- 本地音频转写并生成 SRT 字幕（OpenAI Whisper）
- 经 Skills CLI 一条命令安装全部或单个技能
- 提供技能编写标准：SKILL.md 限 500 行内，重内容放 references/

## 适用场景

- 清理 AI 生成的网页/移动 UI 与文案中的 AI slop 元素
- 本地转写音频并生成字幕
- 为代码库批量生成单元与集成测试
- 为编码代理按需安装单个技能模块

## 场景标签

`语音识别` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Modular, self-contained skills for Claude Code, Codex, and compatible AI coding agents. Each skill lives in its own 
> L16: |Skill|Purpose|Path|

## 星数曲线

```mermaid
xychart-beta
    title "aryankumar06/claude-code-skills 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-13 16 → 2026-12-14 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4ebb2014da1a` · [字段定义](../../DATASET.md)*
