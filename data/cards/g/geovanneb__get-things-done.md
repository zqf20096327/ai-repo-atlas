# geovanneb/get-things-done

⭐ 35 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/geovanneb/get-things-done) · [官网](https://www.npmjs.com/package/@bertonha/getthingsdone) · 个人维护

**为 Claude Code/Codex/Copilot 提供本地化工作记忆的 Markdown 工作区**

本地优先的 work memory 工作区：会议录音经离线转录（Whisper/SenseVoice）后，由 agent 提出上下文变更提案（决策、干系人、术语、模板），用户逐条审批后才写入纯 Markdown/YAML 文件。AI 工具通过 CLAUDE.md、AGENTS.md 或 copilot-instructions.md 读取这些文件后产出交付物，用户的修改意见以 Kaizen 笔记形式回流为新的记忆提案。工作区无需数据库与云账号；提供桌面安装包（macOS 签名/Windows 预览）与 npm 全局 CLI，本地仪表盘绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议经离线语音转录（Whisper/SenseVoice）并生成可检索的转写记录
- agent 提出的上下文变更需人工审批后写入 Markdown 工作区
- 通过 CLAUDE.md/AGENTS.md/copilot-instructions.md 供 AI 工具读取记忆
- 修改反馈以 Kaizen 笔记回流为待审批的指令修正

## 适用场景

- 把会议纪要沉淀为可复用的项目决策与干系人记忆
- 让 AI 代理按个人语气和模板起草客户更新
- 开发者/顾问/创始人管理跨项目的任务看板与工作记忆

## 场景标签

`知识库管理` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Get Things Done is an open-source, local-first **work memory** for **Claude Code, Codex and GitHub Copilot**. It ke
> L29: 3. **The memory is the brain your agent runs on.** Your voice and preferences, output templates, stakeholders, cont
> L146: The app does not require an MCP server or proprietary memory API. You can inspect the files, edit them, back them 

## 星数曲线

```mermaid
xychart-beta
    title "geovanneb/get-things-done 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 22 --> 36
    line [23, 27, 28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-23 23 → 2026-12-22 35（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c6a40afa41a` · [字段定义](../../DATASET.md)*
