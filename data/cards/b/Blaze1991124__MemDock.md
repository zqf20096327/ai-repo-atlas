# Blaze1991124/MemDock

⭐ 5 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Blaze1991124/MemDock) · [官网](https://pypi.org/project/memdock/) · 个人维护 · 中文 README

**给 Claude Code/Cursor/Codex 提供本地 Markdown 记忆的 MCP 服务器**

以 MCP 服务器形式运行的本地记忆库：用 UTF-8 Markdown 卡片（L0/L1/L2 三层）存取 AI 客户端的记忆，仅暴露 mem_index/mem_read/mem_write 3 个 MCP 工具，运行时唯一依赖 mcp 库，其余为 Python 标准库。内置 11 条 fail-closed 预写密钥扫描规则、乐观锁、预写快照与可恢复软删除回收站。支持 external（默认）与 in_repo 两种存储模式，客户端配置通过 .git/info/exclude 隔离，不修改仓库 .gitignore。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个 MCP 工具（mem_index/mem_read/mem_write）提供记忆读写
- 11 条预写密钥扫描规则，写入前阻断且不回显密钥
- external/in_repo 双存储模式，客户端配置隔离于 .git/info/exclude
- memdock init 自动检测并配置 Claude Code、Cursor、Codex、Antigravity 等客户端

## 适用场景

- 为多个 AI 编码客户端共享本地长期记忆
- 团队 Git 仓库中记录记忆但不污染 Git 历史
- 导入已有 Obsidian/Markdown 笔记作为 AI 记忆
- 按 work-projects/investing 等预设结构化管理记忆卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47:  MemDock architecture: AI clients connect via stdio MCP (3 tools) to MemDock Server, passing through an 11-rule fai
> L49: - **Exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard MCP `ToolAnnotations` and handshake 
> L57: - **Zero-Infra**: Plain UTF-8 Markdown cards (`L0` active status, `L1` durable facts, `L2` details) indexed by an i


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0c8c1a04a635` · [字段定义](../../DATASET.md)*
