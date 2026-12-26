# sysid/bkmr

⭐ 274 · Rust · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/sysid/bkmr) · 个人维护

**本地知识管理 CLI：书签/片段/记忆存储与语义检索**

Rust 编写的本地优先知识管理工具，用 SQLite 存储书签、代码片段、shell 命令、markdown 文档与环境变量等内容，按内容类型分发动作（打开、复制、执行、渲染）。检索提供全文 FTS、FZF 模糊搜索与混合搜索（FTS+本地嵌入语义检索，RRF 融合，离线运行无需 API key）。面向开发者与 AI agent：JSON 输出、非交互模式、`_mem_` 系统标签构成 agent 长期记忆读写接口，内置 LSP 服务器供编辑器补全片段，支持备份恢复与版本历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合搜索：FTS+本地嵌入语义检索（离线，无需 API key），结果带相似度与关键词匹配标记
- `_mem_` 系统标签与 hsearch 构成 AI agent 的持久化记忆读写接口
- 内置 LSP 服务器，兼容 VS Code/Vim/Emacs 等编辑器，另有 Neovim 与 IntelliJ 插件
- JSON 备份/恢复机制，按 ID 匹配可恢复已删除或变更的条目

## 适用场景

- 为 AI agent 提供可读写的长期记忆存储与语义检索
- 开发者统一管理书签、代码片段与 shell 命令
- 在编辑器中直接补全和插入代码片段
- 本地离线环境下的全文与语义内容检索

## 场景标签

`Agent 记忆` `知识库管理` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: # Knowledge Management for Humans and Agents
> L26: - **Agent-friendly**: JSON output, non-interactive mode, and `_mem_` system tag for AI agent memory
> L29: - **Privacy-focused**: Fully local — database, embeddings, and search all run offline
> L37: Persistent long-term memory for AI agents. The `_mem_` system tag and `hsearch` (hybrid FTS + semantic search) crea

## 星数曲线

```mermaid
xychart-beta
    title "sysid/bkmr 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 268 --> 275
    line [269, 270, 271, 272, 273, 274, 273, 274, 274]
```

2026-11-27 269 → 2026-12-26 274（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e0ca5576ce73` · [字段定义](../../DATASET.md)*
