# nikolai-vysotskyi/trace-mcp

⭐ 223 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**为 AI 编码 agent 提供代码图谱索引的 MCP 服务器，降低 token 消耗**

trace-mcp 对代码库一次性构建跨语言依赖图，并通过 MCP 协议提供给 Claude Code、Cursor、Codex 等 agent，替代每轮重复读文件的检索方式；支持 81 种语言、91 个框架集成、183 个工具，同一引擎也可索引 Obsidian/Logseq 等 markdown 知识库。另提供 `oneshot` 单次模型调用生成页面并对补丁做隔离验证，可复用现有 Claude Code/Codex 登录。附 Electron 桌面应用提供 GPU 图谱浏览。代码保持本地，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 框架感知的跨语言依赖图，MCP 协议对外提供 183 个工具
- 跨会话决策记忆与历史会话搜索（FTS5）
- oneshot 单次调用生成页面并隔离验证补丁
- 同一图谱支持代码与 markdown 知识库（wikilink/tag/embed）

## 适用场景

- 降低长会话编码 agent 的 token 开销与延迟
- PR 审查时以预计算图谱替代全量文件读取
- 查询改动影响面、请求链路与未测试代码
- 让 agent 同时检索代码库和 Obsidian/Logseq 笔记

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L81: trace-mcp builds a framework-aware graph of your codebase **once**, then serves it through MCP so the agent reasons
> L126: trace-mcp builds a **cross-language dependency graph** from your source code and exposes it through the Model Cont

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 203 --> 224
    line [204, 206, 205, 209, 210, 211, 216, 218, 219, 223]
```

2026-11-23 204 → 2026-12-31 223（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fb25c664cea3` · [字段定义](../../DATASET.md)*
