# jessepinkman9900/claude-second-brain

⭐ 191 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/jessepinkman9900/claude-second-brain) · [官网](https://jessepinkman9900.github.io/claude-second-brain/) · 个人维护

**脚手架工具：搭建由 AI agent 维护的个人知识库**

通过 npx 命令初始化一套 LLM 驱动的个人知识库：将文章、PDF、笔记交给支持 Agent Skills 的 AI agent 读取、归类并写成带交叉链接的 wiki，含摘要、主题页、矛盾标记；搜索由本地 qmd 索引提供，知识库以 git 仓库为准并生成 Obsidian vault（图视图、反向链接、git 同步）。运行需 Node 22+，Obsidian 可选；建索引首次下载约 2GB 模型；兼容 Claude Code、Codex、Cursor、GitHub Copilot 等 10 余个 agent。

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

- 一条 npx 命令完成安装依赖、注册搜索、安装技能与初始化 git
- 6 个技能命令：/brain-ingest、/brain-search、/brain-remember、/lint 等
- qmd 本地全文搜索，回答附 wiki 页引用
- git 仓库为唯一事实源，Obsidian 与多设备同步

## 适用场景

- 把零散文章和 PDF 沉淀成可检索的交叉链接 wiki
- 数月后向 agent 提问并获取带引用的回答
- 用 Obsidian 图视图浏览个人知识网络

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: Drop in an article, PDF or note. Your AI agent reads it, files it into a cross-linked wiki, and answers questions ab
> L17: Needs Node 22+ and an agent that supports Agent Skills. Obsidian is optional.
> L54: Your sources go in on the left. Your brain in the middle is a wiki your agent writes and cross-links, with qmd inde

## 星数曲线

```mermaid
xychart-beta
    title "jessepinkman9900/claude-second-brain 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 205
    line [46, 48, 64, 70, 72, 91, 110, 160, 166, 172, 173, 175, 176, 179, 180, 184, 185, 187, 189, 190, 191, 191]
```

2026-11-07 46 → 2026-12-07 191（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `63009c0e08a9` · [字段定义](../../DATASET.md)*
