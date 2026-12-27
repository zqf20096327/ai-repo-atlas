# littleshell112/MemDock

⭐ 22 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/littleshell112/MemDock) · [官网](https://pypi.org/project/memdock/) · 个人维护 · 中文 README

**给 Claude Code/Cursor/Codex 提供本地 Markdown 记忆的 MCP 服务器**

以 MCP 服务器形式为 AI 编码客户端提供本地优先的记忆层：记忆卡片为纯 UTF-8 Markdown（L0/L1/L2 三层），用内存 mtime 缓存索引，无需 Docker、向量数据库或独立 LLM API key。提供 mem_index/mem_read/mem_write 三个 MCP 工具，写入前经 11 条 fail-closed 凭据扫描规则、乐观锁与快照备份，支持 external/in_repo 两种存储模式、Obsidian 导入与四种空间预设。唯一运行时依赖为 mcp 包，经 PyPI 用 uv 安装，Apache-2.0 许可。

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

- 3 个 MCP 工具（mem_index/mem_read/mem_write）提供 Markdown 记忆读写
- 写入前 11 条 fail-closed 凭据扫描规则，零密钥回显
- external/in_repo 两种存储模式，通过 .git/info/exclude 隔离避免 Git 污染
- memdock init 自动配置 Claude Code、Cursor、Codex、Antigravity 等客户端

## 适用场景

- 为多个 AI 编码客户端配置共享的项目知识记忆
- 团队仓库中存放项目事实且不污染 Git 历史
- 把现有 Obsidian/Markdown 笔记导入为 agent 记忆卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L50: - **Exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard MCP `ToolAnnotations` and handshake 
> L51: - **Single runtime dependency**: `mcp>=2.4.0,<3` (everything else is pure Python standard library).
> L90: ### Claude Code & Cursor

## 星数曲线

```mermaid
xychart-beta
    title "littleshell112/MemDock 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 23
    line [5, 7, 22]
```

2026-12-25 5 → 2026-12-27 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2b002ddf1b47` · [字段定义](../../DATASET.md)*
