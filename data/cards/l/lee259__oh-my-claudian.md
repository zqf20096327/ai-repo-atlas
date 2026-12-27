# lee259/oh-my-claudian

⭐ 22 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lee259/oh-my-claudian) · [官网](https://community.obsidian.md/plugins/oh-my-claudian) · 个人维护 · 中文 README

**Obsidian 插件：逐行审阅 AI 编辑并跨 10 个 CLI agent 交接上下文**

基于 Claudian 的独立维护分支，以 Obsidian 桌面插件形式运行，接入 10 个本地 CLI agent（Claude Code、Codex、Cursor Agent、Hermes Agent 等）。核心机制：对回复与文件 diff 添加评论并一起发送、按文件粒度撤销本会话内已验证的文本编辑（上限 256 KiB）、将任务草稿编辑后交接给另一 agent、PDF 选页本地抽取文本转笔记。无遥测，数据从本机直连所选 provider。开发需 Node.js 24 与 pnpm。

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

- 逐行引用回复并评论文件 diff，反馈合并发送
- 变更列表中按文件撤销编辑，支持 Undo all
- 在 10 个本地 CLI agent 之间交接并编辑任务草稿
- PDF 选页本地抽取文本，单次限 25 MB/10 页/24,000 字符

## 适用场景

- 在 Obsidian 笔记库中让 AI 修改笔记后逐条审阅并选择性保留
- 把同一草稿交给另一个 agent 征求第二意见
- 从 PDF 摘录生成可撤销的 Markdown 笔记并与现有笔记比对

## 场景标签

`编码 Agent` `AI 写作` `知识库管理` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L9: **Review AI edits line by line in Obsidian.**
> L13: Oh My Claudian is an independently maintained fork of Claudian with 10 local CLI agents. Hand a draft from Claude C
> L94: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "lee259/oh-my-claudian 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 22, 22]
```

2026-11-28 20 → 2026-12-27 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f40c45b66f89` · [字段定义](../../DATASET.md)*
