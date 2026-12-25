# lee259/oh-my-claudian

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lee259/oh-my-claudian) · [官网](https://community.obsidian.md/plugins/oh-my-claudian) · 个人维护 · 中文 README

**在 Obsidian 中运行 Codex/Claude Code 等 agent 的插件**

一款 Obsidian 社区插件，在笔记软件内托管 10 种编码 agent CLI（Claude Code、Codex、Antigravity CLI、Cursor Agent、Grok Build、OpenCode、OMP、Pi、DeepSeek Harness、Hermes Agent）。用户以 @ 提及笔记发起请求，查看 agent 读取了哪些文件、审批工具调用、对比文件 diff，将回复保存为 Markdown 或做内联编辑。插件本地运行，请求发往用户已配置的 CLI 与模型账户；需 Obsidian desktop 1.7.2+ 及至少一个受支持的 agent，provider 订阅与 API 费用另计。为 Yishen Tu 的 Claudian 的独立维护 fork，MIT 许可，界面支持 10 种语言。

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

- 接入 10 种编码 agent CLI，可在对话中切换或交接给另一 agent
- @ 提及笔记发起请求，回复中 wikilink 可跳回来源笔记
- 工具调用审批提示与编辑 diff 展示（支持时）
- 支持分支会话、子代理任务列表与 Zen 模式阅读

## 适用场景

- 在 Obsidian 里让 agent 汇总多篇笔记并生成带来源链接的行动计划
- 选中草稿文本让 agent 提出改写并对比 diff 后接受或拒绝
- 从 PDF 插入指定页文本作为 agent 上下文
- 回溯某条结论来自哪篇笔记的哪段内容

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L15: Claude Code · Codex · Antigravity CLI · Cursor Agent · Grok Build · OpenCode · Oh My Pi (OMP) · Pi · DeepSeek Harne
> L110: You need **Obsidian desktop 1.7.2+** and one supported agent. The plugin is free and MIT-licensed, with an interfa
> L154: Oh My Claudian is an independently maintained fork of Claudian by Yishen Tu. It retains the original MIT license a

## 星数曲线

```mermaid
xychart-beta
    title "lee259/oh-my-claudian 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-26 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `43df9b64064a` · [字段定义](../../DATASET.md)*
