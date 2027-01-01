# costiash/llm-wiki

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/costiash/llm-wiki) · [官网](https://costiash.github.io/llm-wiki/) · 个人维护

**为 Claude Code 提供带独立校验与原子提交的源码级研究 wiki**

命令行工具与一组 Claude Code 技能：把论文、网页、笔记转成纯 Markdown 的源码溯源 wiki，每条声明链接到原始来源。机制上把 Claude 当作不可信起草者：一个会话在 staging 起草，Python 确定性检查 frontmatter 与 wikilinks，另一个独立校验会话对照 raw/ 不可变原文逐页核验后才原子提交；带两阶段事务、崩溃恢复、SHA-256 哈希链日志。零第三方运行时依赖，本地网页查看器可在浏览器浏览图与溯源。要求 Linux/macOS（macOS 与 WSL 未实测）、Python 3.10+、Claude Code 2.1.354+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 起草、确定性检查、独立会话校验、原子提交四段流水线，无会话自评自改
- 两阶段事务（tx.json）、锁排序、崩溃恢复与 SHA-256 监管链日志
- 纯 Markdown + 零第三方运行时依赖，原生兼容 Obsidian，内置只读浏览器查看器
- /wiki-consult 答案附带来源链接、校验备注与经校准的 doubt 分数

## 适用场景

- 把长期研究的论文与网页沉淀成可溯源、可核查的 wiki
- 在项目内对代码相关提问获得经二次会话核验的答案
- 用本地浏览器查看引用图谱与每页的溯源记录

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7: A source-grounded research wiki for your project that Claude writes, an independent session checks, and deterministi
> L16: It is a command-line tool and a set of skills for Claude Code. The wiki is a folder of Markdown files that works di
> L28: - **No session grades its own homework.** One Claude session drafts in staging, deterministic Python checks frontma

## 星数曲线

```mermaid
xychart-beta
    title "costiash/llm-wiki 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `74ba6441195b` · [字段定义](../../DATASET.md)*
