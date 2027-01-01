# suwonleee/llmwiki

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/suwonleee/llmwiki) · 个人维护 · 中文 README

**为编码 agent 会话生成本地项目 wiki 并按遗忘曲线提问复习**

在用户自己的 git 仓库内维护 docs/wiki/ 目录，Claude Code、Codex、OpenCode 在提交时向其写入不超过 10 行的决策备忘，后续会话按主题检索页面并读取，遇到与既往决策冲突的请求会先提示用户。存储与检索在本机用 Bun 和 SQLite 完成，页面为 OKF v0.2 格式的 Markdown。提供 /wiki-quiz 遗忘曲线测验帮助开发者记住自己的决策。三种安装方式：完整安装（Git + Bun 1.2.21+）、插件方式、或仅向 AGENTS.md 粘贴片段的无安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提交时自动附加不超过 10 行的决策备忘，可在 diff 中审阅
- 按页面标题主题检索，会话起始上下文开销 3–7 KB
- /wiki-quiz 按遗忘曲线对用户自己的决策提问
- Markdown + OKF v0.2 格式，数据保留在用户自己的 git 仓库

## 适用场景

- 让新会话的编码 agent 知晓项目既往决策及原因
- 记录并避免重复已发生过的失败方案
- 通过每日测验巩固对自己项目决策的记忆

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: llmwiki keeps your project's decisions in `docs/wiki/`, a folder inside your own git repository. Claude Code, Codex 
> L16: - **Yours:** Markdown in git, in the Open Knowledge Format (OKF v0.2). Storage and search run on your machine with 

## 星数曲线

```mermaid
xychart-beta
    title "suwonleee/llmwiki 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-01 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c73c23ee96b8` · [字段定义](../../DATASET.md)*
