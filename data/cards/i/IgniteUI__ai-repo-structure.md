# IgniteUI/ai-repo-structure

⭐ 15 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/IgniteUI/ai-repo-structure) · [官网](https://igniteui.github.io/ai-repo-structure/) · 组织维护

**教开发者用 AGENTS.md 等文件组织 AI 就绪仓库的模板与教程**

该仓库是关于 AI 编码工具仓库组织的参考模板与学习课程：以自身真实的 `.claude/`、`.github/`、`.codex/` 配置作为实例，讲解 `AGENTS.md`、`CLAUDE.md`、Copilot instructions、自定义 agent、skills 与 hooks 各自的职责划分与放置位置，并提供三种工具的对照表。附 17 模块的 LEARN.md 课程与可复制模板；采用方式为 git clone 后阅读或按最小配置（README.md + AGENTS.md）复制到自己的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时是模板、参考实现与学习仓库，其自身 AI 配置即示例
- 提供 Claude Code / GitHub Copilot / OpenAI Codex 的文件对照表
- LEARN.md 含 17 个模块课程，每模块带可复制模板与示例
- 内置 use-this-repo 与 adopt-this-repo 两个共享技能用于结构理解与迁移规划

## 适用场景

- 从零搭建支持 AI 编码工具的新仓库
- 整理已有仓库中混乱的 AI 指令文件
- 让编码 agent 按 adopt-this-repo 技能生成迁移计划

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L23: This repository shows a clean alternative. It is a **template**, a **reference implementation**, and a **learning r
> L93: **1. Learn the structure.** Read LEARN.md. Each module explains one file type and gives you a template and an examp

## 星数曲线

```mermaid
xychart-beta
    title "IgniteUI/ai-repo-structure 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-24", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a293a3217639` · [字段定义](../../DATASET.md)*
