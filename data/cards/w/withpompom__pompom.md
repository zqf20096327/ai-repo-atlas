# withpompom/pompom

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/withpompom/pompom) · [官网](https://withpompom.com) · 组织维护

**本地优先的 Markdown 笔记本，内置语义搜索、AI 问答与任务管理**

Pompom 是一个运行在本机的 Markdown 笔记应用：每日笔记（Today）、按主题分组的知识图谱（Graph）与基于 Git 的笔记历史，笔记为带 YAML 属性、[[wikilinks]] 与标签的纯 Markdown 文件。核心交互集中于一条命令栏：Find 支持中英文语义搜索（本地下载模型）、Ask 基于引用笔记回答问题（预览版需用户提供 Claude API key）、Act 可添加任务。通过 MCP 连接 Claude Desktop、Codex 等 AI 工具读取或追加笔记，支持私有笔记隔离。安装后以浏览器页面或 PWA 形式使用，支持 macOS 14+（Apple silicon）、Linux、Windows 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Find/Ask/Act 一条命令栏：中英文语义搜索、引用笔记的问答、自然语言添加任务
- 笔记为本地纯 Markdown 文件，含 Git 历史与七日以上保存选项
- 通过 MCP 连接 Claude Desktop、Codex 等工具读写笔记，追加内容带署名可撤销
- 本地搜索模型需确认后下载；Ask 发送到 Anthropic 前需配置 API key

## 适用场景

- 在本地管理跨语言（中英文）的笔记与日记并相互链接
- 用语义搜索和引用式问答查找散落在笔记中的信息
- 从每日笔记自动同步段落到相关主题笔记并生成待办
- 让 Claude Desktop 等 AI 工具通过 MCP 读取或整理笔记

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L117: **No account. No telemetry.** Pompom listens only on your computer. Your notes are plain Markdown files with YAML 
> L120: - **Ask is optional.** In this preview version, Ask uses your Claude API key to send your question and relevant pa
> L121: - **AI tools** such as Claude Desktop and Codex connect through MCP. You can let a tool read your notes or add its

## 星数曲线

```mermaid
xychart-beta
    title "withpompom/pompom 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `06ffa0410a14` · [字段定义](../../DATASET.md)*
