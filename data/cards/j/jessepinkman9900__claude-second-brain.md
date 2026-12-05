# jessepinkman9900/claude-second-brain

⭐ 190 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/jessepinkman9900/claude-second-brain) · [官网](https://jessepinkman9900.github.io/claude-second-brain/) · 个人维护

**脚手架工具：为个人知识库生成 Obsidian+AI 代理+本地搜索的结构**

一个 npm CLI 脚手架，运行后通过四个提示完成初始化：安装依赖、注册搜索、安装 agent 技能并初始化 git 仓库。产出一个由 AI 编码代理维护的交叉链接 wiki（含摘要、主题页、矛盾标记）、基于 qmd 的本地搜索索引，以及配置好 graph view、反向链接与 git 同步的 Obsidian vault。需要 Node 22+ 与支持 Agent Skills 的代理，Obsidian 可选；首次建索引导入约 2GB 模型。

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

- 一条 npx 命令完成知识库脚手架搭建（四提示初始化）
- /brain-ingest、/brain-search 等 5 个 agent 技能实现读取、问答与索引维护
- 兼容 Claude Code、Codex、Cursor、GitHub Copilot 等 15+ 代理
- 以 git 仓库为唯一事实源，支持 GitHub、Cloudflare Artifacts 等远程

## 适用场景

- 把文章、PDF、笔记整理成交叉链接的个人 wiki 并长期提问
- 在手机 Obsidian 上阅读与同步知识库
- 让任意 AI 编码代理读取并扩展同一份知识库

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: Drop in an article, PDF or note. Your AI agent reads it, files it into a cross-linked wiki, and answers questions ab
> L17: Needs Node 22+ and an agent that supports Agent Skills. Obsidian is optional.
> L19: Running npx claude-second-brain: answer four prompts, and it installs dependencies, registers search, installs skil

## 星数曲线

```mermaid
xychart-beta
    title "jessepinkman9900/claude-second-brain 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 204
    line [46, 48, 64, 70, 72, 91, 110, 160, 166, 172, 173, 175, 176, 179, 180, 184, 185, 187, 189, 190, 190]
```

2026-11-02 46 → 2026-12-05 190（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7eaf6bed6f74` · [字段定义](../../DATASET.md)*
