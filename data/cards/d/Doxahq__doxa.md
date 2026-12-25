# Doxahq/doxa

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Doxahq/doxa) · [官网](https://doxa.so) · 组织维护

**面向 AI agent 的文档平台：从代码生成并持续同步文档**

Doxa 是一个文档托管与生成平台：Doxabot 从代码仓库生成文档初稿，并在每次 merge 后读取 diff 更新受影响页面；外部 agent（Claude Code、Cursor、Codex、VS Code）通过 MCP 服务器以 OAuth 方式读写、分支、预览和发布文档，发布前需人工批准。文档为纯 MDX 文件可随时导出。提供 doxa.so 云服务和从本仓库自托管两种运行方式，许可证为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Doxabot 从代码仓库生成文档并按 merge diff 增量更新
- MCP 服务器（mcp.doxa.so）支持 agent 读取、编辑、分支、预览与发布
- agent 在分支上工作，发布/恢复/删除需人工批准
- 文档为纯 MDX，可随时导出；支持云服务或 Apache 2.0 自托管

## 适用场景

- 为代码仓库自动生成并维护文档站点
- 让 Claude Code/Cursor 等 agent 通过 MCP 协作编辑文档
- 自托管一套完整文档平台并保留内容所有权

## 场景标签

 · 领域:开发者工具/文档

## 证据(README 行号)

> L5:  The agent-native documentation platform.
> L22: - **What it is:** a documentation platform that writes, hosts and updates the docs for a code repository.
> L23: - **What is new:** agents are first-class users. Doxabot writes the docs. Your own agent (Claude Code, Cursor, Code

## 星数曲线

```mermaid
xychart-beta
    title "Doxahq/doxa 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 4 --> 23
    line [5, 6, 9, 10, 12, 15, 16, 17, 20, 21, 22, 22]
```

2026-11-29 5 → 2026-12-25 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `73cb70796df7` · [字段定义](../../DATASET.md)*
