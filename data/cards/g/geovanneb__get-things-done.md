# geovanneb/get-things-done

⭐ 35 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/geovanneb/get-things-done) · [官网](https://www.npmjs.com/package/@bertonha/getthingsdone) · 个人维护

**本地 Markdown 工作记忆：为 AI 编码代理提供项目上下文**

面向 Claude Code、Codex 与 GitHub Copilot 的本地优先工作记忆工具：会议录音/导入经本机转录（Whisper、SenseVoice），代理比对现有工作区提出记忆变更，用户逐条审核后写入纯 Markdown/YAML 文件（人物、决策、术语、模板、任务历史）。代理通过 CLAUDE.md/AGENTS.md 等指令文件读取记忆生成交付物，反馈以 Kaizen 笔记回流审核。提供桌面安装包（macOS/Windows）、npm 全局 CLI 与浏览器仪表盘；无数据库与云账号，可选本地 SQLite 索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区为纯 Markdown/YAML 文件夹，无数据库服务，文件为唯一事实来源
- 离线语音转录：Whisper 与 SenseVoice 在本机运行，一次性下载模型
- 记忆变更经人工审核后生效；反馈以 Kaizen 笔记回流入库
- 仪表盘含任务板、会议流程、搜索与审查，支持四种界面语言

## 适用场景

- 把会议结论整理为可检索的项目记忆供代理后续使用
- 让 AI 代理按个人语气与模板起草面向客户的更新
- 在本地环境管理干系人、决策与任务历史，不依赖云服务

## 场景标签

`知识库管理` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Get Things Done is an open-source, local-first **work memory** for **Claude Code, Codex and GitHub Copilot**. It ke
> L72: - **Offline speech-to-text:** Whisper and SenseVoice run on your computer after a one-time model download.
> L89: Claude Code can analyze and apply updates from the dashboard using your installed CLI and supported sign-in. Option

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `30120caea4d6` · [字段定义](../../DATASET.md)*
