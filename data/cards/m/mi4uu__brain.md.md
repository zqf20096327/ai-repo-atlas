# mi4uu/brain.md

⭐ 40 · TypeScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/mi4uu/brain.md) · 个人维护

**面向个人与 AI agent 的本地优先 Markdown 笔记库，内置 MCP 服务器**

本地运行的 Markdown 笔记应用：Obsidian 兼容语法（wikilink、mermaid、frontmatter）、图形视图、实时编辑预览、表格可视化编辑、视图查询等。内置 MCP 服务器（streamable HTTP），提供 20 个工具与 2 个资源，Claude Desktop、Claude Code、Cursor 等 MCP 客户端可读写笔记；支持按文件夹的 agent 读写权限、写入冲突检测、git 自动提交审计与 agent 改动回滚。可选语义检索（bge-small-en-v1.5 本地 WASM ONNX 嵌入），开箱无需 API key。单一 Bun 二进制分发，AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器暴露 20 工具/2 资源，支持按文件夹的 agent 读写权限
- 每次保存分块嵌入建立本地向量索引，默认本地 WASM ONNX 嵌入器
- git 自动提交记录作者归属，可查看并回滚 agent 的改动
- 单文件二进制，无 Electron、无原生依赖，完全可离线运行

## 适用场景

- 作为 Obsidian 兼容的本地 Markdown 笔记库管理个人知识
- 让 Claude Code/Cursor 等 agent 通过 MCP 读写、搜索、查询笔记
- 把私有笔记作为 agent 的记忆层，按文件夹隔离敏感内容
- 审计并回滚 agent 对笔记做出的修改

## 场景标签

`知识库管理` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first second brain for you, and for your AI agents.**
> L27: |**MCP server (streamable HTTP)**|20 tools and 2 resources mounted on the same port. Claude Desktop, Claude Code, C
> L82: Model Context Protocol.

## 星数曲线

```mermaid
xychart-beta
    title "mi4uu/brain.md 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-12-07"]
    y-axis "stars" 33 --> 41
    line [34, 36, 37, 38, 39, 40, 40]
```

2026-11-07 34 → 2026-12-07 40（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `af76cd12b03b` · [字段定义](../../DATASET.md)*
