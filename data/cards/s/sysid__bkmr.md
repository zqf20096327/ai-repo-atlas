# sysid/bkmr

⭐ 274 · Rust · BSD-3-Clause · 推送 2026-12-26 · [GitHub](https://github.com/sysid/bkmr) · 个人维护

**面向人与 AI agent 的本地知识管理 CLI：存储并语义检索各类内容**

Rust 编写的本地知识管理工具，将 URL 书签、代码片段、Shell 命令、Markdown 笔记、环境变量等存入 SQLite 数据库，提供全文检索与 FTS+语义混合检索（本地嵌入，离线运行，无需 API key）。针对 AI agent 提供持久记忆接口：`_mem_` 系统标签配合 hsearch 读写记忆，并可向 agent skills 目录安装 bkmr-memory 技能协议。附 JSON 输出、非交互模式、LSP 服务器及 Neovim/IntelliJ 编辑器插件。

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

- FTS+语义混合检索，本地嵌入离线运行，无需 API key
- _mem_ 标签与 hsearch 构成 agent 持久记忆读写接口
- bkmr skill install 将记忆协议装入 agent skills 目录
- 内置 LSP 服务器，支持 VS Code/Vim/Emacs/JetBrains 等编辑器

## 适用场景

- 为 AI agent 提供可持久化、可检索的长期记忆存储
- 统一管理书签、代码片段、脚本与 Markdown 笔记
- 在编辑器内通过 LSP 补全直接调用代码片段
- 用 JSON 输出与非交互模式接入自动化流水线

## 场景标签

`Agent 记忆` `知识库管理` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10: # Knowledge Management for Humans and Agents
> L26: - **Agent-friendly**: JSON output, non-interactive mode, and `_mem_` system tag for AI agent memory
> L37: Persistent long-term memory for AI agents. The `_mem_` system tag and `hsearch` (hybrid FTS + semantic search) crea

## 星数曲线

```mermaid
xychart-beta
    title "sysid/bkmr 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 268 --> 275
    line [269, 270, 271, 272, 273, 274, 273, 274, 274]
```

2026-11-28 269 → 2026-12-27 274（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0fb332dfc42c` · [字段定义](../../DATASET.md)*
