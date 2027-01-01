# Vocaler-AI/music-skills

⭐ 40 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Vocaler-AI/music-skills) · [官网](https://skills.vocaler.ai) · 组织维护

**面向音乐创作者的 AI agent 技能集合：写歌、提示词、制作与发行**

Vocaler 发布的开源 AI 技能集合，每个技能是一个含 SKILL.md 的文件夹，采用开放的 Agent Skills 格式，可在 Claude Code、Codex、Gemini CLI、Copilot、Cursor 及任何读取技能的 agent 中使用；其他聊天机器人可粘贴 SKILL.md 作为指令。技能覆盖六个类目：作词作曲、AI 音乐生成提示词、创作者配乐、音乐制作、乐理知识、发行发布。部分技能标注 model-aware，附带 references/models.md 覆盖 Suno v6、Udio、Lyria 等音乐模型并按模型适配输出格式。通过 npx skills add 安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个技能为 Agent Skills 格式的 SKILL.md 文件夹，兼容多种 agent 工具
- model-aware 技能附带模型参考文件，覆盖 Suno、Udio、Lyria、ACE-Step 等
- 六个类目 30+ 技能：作词、AI 音乐提示词、配乐、制作、乐理、发行
- npx skills add 一条命令安装全部或单个技能

## 适用场景

- 让 agent 帮我起草、修改可演唱的歌词并检查韵律
- 为 Suno 等音乐模型生成符合其格式的提示词
- 为 YouTube、播客、游戏规划背景音乐与提示
- 准备发行元数据、封面图提示与发行计划

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: Open-source AI skills for music, made by Vocaler. Each skill is a folder with a `SKILL.md` in the open
> L23: Most skills work the same with any music model. The model-aware ones (marked below) ship with

## 星数曲线

```mermaid
xychart-beta
    title "Vocaler-AI/music-skills 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 41
    line [21, 22, 23, 28, 29, 31, 32, 34, 33, 35, 36, 37, 38, 39, 40]
```

2026-12-03 21 → 2027-01-01 40（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f43cf93292e4` · [字段定义](../../DATASET.md)*
