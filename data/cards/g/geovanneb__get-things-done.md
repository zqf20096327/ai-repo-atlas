# geovanneb/get-things-done

⭐ 32 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/geovanneb/get-things-done) · [官网](https://www.npmjs.com/package/@bertonha/getthingsdone) · 个人维护

**给 AI 编码代理的本地优先工作记忆：Markdown 管理项目、人脉与决策**

面向 Claude Code、Codex 与 GitHub Copilot 的本地优先工作记忆工具：会议记录经本地转录后，由 agent 对比现有工作区提出上下文变更提案，用户逐条审核后写入纯 Markdown/YAML 文件；任务执行时 agent 通过各自指令文件读取这些记忆生成交付物，用户反馈经 Kaizen 笔记回流审核。含本地 dashboard（任务板、搜索、insights）、离线语音转录（Whisper/SenseVoice）。桌面版含 Git，CLI 需 Node.js 20.19+；本地存储非加密，云 agent 调用会将读取内容发给其提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议→提案→人工审核→Markdown 记忆的闭环流程
- 本地离线转录支持 Whisper 与 SenseVoice，dashboard 绑定 127.0.0.1
- 通过 CLAUDE.md/AGENTS.md/copilot-instructions.md 集成三种 agent 工具
- 无需数据库服务与云账号，文件为唯一事实来源

## 适用场景

- 把会议纪要沉淀为可被 AI 代理读取的项目记忆
- 让 AI 按我的语气和模板起草项目更新等交付物
- 在本地管理干系人、决策与术语，无云端账号

## 场景标签

`知识库管理` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Get Things Done is an open-source, local-first **work memory** for **Claude Code, Codex and GitHub Copilot**. It ke
> L29: 3. **The memory is the brain your agent runs on.** Your voice and preferences, output templates, stakeholders, cont

## 星数曲线

```mermaid
xychart-beta
    title "geovanneb/get-things-done 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 14 --> 33
    line [15, 16, 19, 20, 22, 23, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-13 15 → 2026-12-12 32（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cfdf860a7cfe` · [字段定义](../../DATASET.md)*
