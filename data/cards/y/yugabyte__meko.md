# yugabyte/meko

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/yugabyte/meko) · [官网](https://mekodata.ai) · 组织维护

**为 AI Agent 提供共享记忆与上下文的本地上下文引擎**

Meko 以单个二进制提供命令行、服务端、MCP 工具与 REST API，将记忆、共享知识、对话与决策痕迹存放在受管 datapack 中，支持混合检索（语义+关键词、cross-encoder 重排）、对话记忆抽取与上传文件的自动分块和嵌入，嵌入与重排在本地运行。通过 `meko agent connect` 接入 Claude Code、Codex 等 MCP 客户端，可链接 Meko Cloud 同步 datapack。仅支持 Apple Silicon Mac 与 x64/arm64 Linux。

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

- 单二进制集成 CLI、服务端、MCP 工具与 REST API
- datapack 数据包：独立的记忆、知识、对话与决策痕迹空间
- 混合检索+cross-encoder 重排，嵌入与重排本地运行
- 内置 Kode 扩展：浏览器/手机管理多个 Claude Code、OpenCode、Kiro 会话

## 适用场景

- 给本地 Claude Code/Codex 等 agent 接入共享记忆与知识库
- 跨多个编码会话沉淀设计决策与经验供互相学习
- 把 PDF/Markdown/CSV 等文档建成可检索的知识库
- 通过 REST API 或 MCP 从自己的应用读写上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **The Context Engine for Agentic Applications**
> L14: a single binary that has the command line, the server, the MCP tools and the REST API.
> L50: Give agents like Claude, Codex, or any MCP client, Meko's context. `meko agent connect` adds Meko

## 星数曲线

```mermaid
xychart-beta
    title "yugabyte/meko 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 30
    line [13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 29, 29]
```

2026-11-24 13 → 2026-12-23 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2cc2a16efa11` · [字段定义](../../DATASET.md)*
