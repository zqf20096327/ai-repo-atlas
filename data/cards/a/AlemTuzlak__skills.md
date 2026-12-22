# AlemTuzlak/skills

⭐ 47 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/AlemTuzlak/skills) · 个人维护

**为 AI 编码助手提供的个人技能集：把 PR/想法转成营销与内容产物**

作者个人使用的 agent 技能集合，输入可以是 PR URL、git ref 范围、文件路径或自由文本，输出营销简报、博客、changelog、社交文案、新闻信、视频脚本、渲染 mp4 视频、架构影响文档、Slidev/Three.js 演示、课程与文档。打包为 Claude Code 插件，但技能本身是标准 SKILL.md 文件，README 声明可直接放入 Claude Code、Copilot CLI、Codex CLI、Gemini CLI、Cursor、Grok 的技能目录。营销技能可经 /marketing-pipeline 组合串联，另有 8 个功能实现类技能由 /build-feature 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 个 SKILL.md 格式技能，覆盖营销、文档、演示、课程、视频
- 每个技能接受 PR URL、git ref 范围、文件路径或自由文本等多种输入
- /marketing-pipeline 串联营销技能，前一步输出作为下一步输入
- transcribe-video 技能用本地 Whisper 做词级时间戳转录

## 适用场景

- 发布新版本时自动生成 changelog、博客与社交文案
- 把一个 PR 转成 30 秒宣传视频并渲染为 mp4
- 为技术分享生成研究过的 Slidev 或 3D 演示文稿
- 按标准流程实现新功能（规划、测试、修复 bug）

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L3: Personal Agent Skills I use across every project. They turn a PR, a git ref, or a freeform idea into marketing brief
> L7: Packaged as a Claude Code plugin, but the skills themselves are plain `SKILL.md` files with standard YAML frontmatte

## 星数曲线

```mermaid
xychart-beta
    title "AlemTuzlak/skills 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-23 45 → 2026-12-22 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6a9867796206` · [字段定义](../../DATASET.md)*
