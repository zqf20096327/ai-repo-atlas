# alibaba-damo-academy/ScholarSeed

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/alibaba-damo-academy/ScholarSeed) · [官网](https://scholarseed.damo.alibaba.com/) · 组织维护 · 中文 README

**面向研究者的本地优先 AI 科研工作台：检索、阅读、写作**

基于 Electron 的科研工作台，将 PDF 阅读、文献库、知识管理与学术写作组织在同一项目空间内。内置 agentic-search、literature-review、pdf-evidence 等 Skill 工作流，AI 回答提供可回溯的引文与证据定位；文献元数据来自 OpenAlex、arXiv，支持导入本地 PDF、BibTeX、RIS 及连接 Zotero。数据以本地 SQLite 存储，Agent 在隔离环境中运行并需逐项授权。安装包支持 macOS 与 Windows，也可从源码构建（Node.js/pnpm/uv）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PDF 阅读、文献检索、引用溯源与学术写作集成在同一项目空间
- 可扩展的 Skills/Plugins/MCP/Agent 运行时四类扩展机制
- 本地 SQLite 存储与隔离沙箱化的 Agent 执行环境
- 模型目录覆盖 Qwen、OpenAI、Claude、DeepSeek 等，支持任意 OpenAI 兼容端点

## 适用场景

- 从研究问题出发做文献发现并生成结构化综述
- 阅读 PDF 时对选中段落做解释、翻译与证据核对
- 将实验室的文献筛选方法封装成可复用 Skill
- 在本地管理文献、笔记与项目产出

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10:  Search, read, ask, verify, and build, with your own models, using your own skills and plugins, on your own machine
> L110: - **Runtime interfaces** provide a development route for adding agent engines. Codex is the currently included exe
> L129: - Local SQLite; projects are folders you own. Data lives in `~/.scholarseed` (override with `SCHOLARSEED_HOME`).

## 星数曲线

```mermaid
xychart-beta
    title "alibaba-damo-academy/ScholarSeed 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 37 --> 56
    line [38, 39, 43, 44, 46, 48, 50, 51, 52, 55, 55]
```

2026-11-08 38 → 2026-12-04 55（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5075052094af` · [字段定义](../../DATASET.md)*
