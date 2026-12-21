# mrigankad/novelos

⭐ 72 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/mrigankad/novelos) · [官网](https://ai.lounge.ai/p/a3cf92bd-693b-44b8-a88e-31b79da752bd) · 个人维护

**多智能体小说写作工作室：带持续故事记忆与连贯性引擎**

面向小说作者的写作工作室，由共享同一本书记忆的多角色智能体协作：Architect 拆分章节为带字数预算的节拍，Scribe 逐节起草，Editor 做行文与结构编辑，Guardian 对照 Codex 做连贯性检查并引用证据，Curator 管理文风，Researcher 做带引用的事实检索。稿件编辑器支持快照、版本 diff、全书查找替换与 EPUB/DOCX/PDF 等导出。通过 Claude Code/Codex 登录、Ollama 本地模型或 API key 接入模型；书籍数据保存在本机，版本 0.0.1，更新前需备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五角色编辑部流水线（规划/起草/编辑/连贯性/文风）加自定智能体
- 确定性连贯性检查：休眠情节线、死亡角色行动、物件重现等并引用原文证据
- 共享记忆库按相关性/重要性/新鲜度排序召回，可固定、编辑、删除
- MCP 服务器支持 Claude Code、Cursor、Codex 读写正典与运行连贯性检查

## 适用场景

- 从章节规划到逐节起草完成整本长篇小说
- 写作中自动发现并记录情节前后矛盾
- 用自己的文风样本训练 Voice DNA 并让起草遵循该文风
- 通过私人链接让测试读者在手机上阅读并回传笔记

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Write a novel with a cast of agents that share one memory of your book. They plan, draft in your voice, and catch w
> L52: - **Agent room.** Architect (plans), Scribe (drafts), Editor (line and structural edits), Guardian (continuity), Cu
> L105:  - **An API key.** Add it under Connections, or put it in `.env` (see `.env.example`), for Anthropic, OpenAI, Gemi

## 星数曲线

```mermaid
xychart-beta
    title "mrigankad/novelos 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 64 --> 73
    line [65, 66, 67, 68, 69, 70, 72, 72]
```

2026-12-10 65 → 2026-12-21 72（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `57fc743dd41c` · [字段定义](../../DATASET.md)*
