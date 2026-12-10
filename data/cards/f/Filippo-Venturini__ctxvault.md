# Filippo-Venturini/ctxvault

⭐ 71 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Filippo-Venturini/ctxvault) · [官网](https://filippo-venturini.github.io/ctxvault/) · 个人维护

**AI agent 的本地记忆基础设施库：按类型组织的 vault 存储**

将 agent 记忆组织为目录形式、可声明类型的 vault：语义（文档向量化检索）、技能（markdown 程序）、情景（双时间线事实，支持取代/废止/重开）。隔离与访问控制在基础设施层实现，vault 为磁盘上可直接读写的普通目录。通过 Python 客户端、CLI、HTTP API 与 MCP server 四种接口暴露同一 vault 层，附带浏览器查看器（只读、本地、可导出 HTML）。安装需 Python 3.10+，无云服务与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种记忆类型 vault：语义、技能、情景，含双时间线事实管理
- 结构化隔离与按 agent 的 vault 访问控制
- CLI/HTTP/MCP/Python 四种接口访问同一存储层
- 本地只读查看器 `ctxvault ui`，支持导出为单文件 HTML

## 适用场景

- 为多 agent 系统配置互相隔离的私有/共享知识库
- 让 MCP 兼容客户端（如 Claude Desktop）跨会话记住上下文
- 审计 agent 自主写入记忆的内容，并人工补充文档
- 为 agent 添加程序性技能库（markdown 流程）与带时间有效期的事实库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: The result is a memory layer that behaves like real infrastructure: typed, composable, observable, persistent and e
> L120: **MCP server**: For autonomous agents. Give any MCP-compatible client direct vault access with no integration code

## 星数曲线

```mermaid
xychart-beta
    title "Filippo-Venturini/ctxvault 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-10"]
    y-axis "stars" 61 --> 72
    line [62, 63, 64, 68, 69, 70, 71, 71]
```

2026-11-11 62 → 2026-12-10 71（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `23a7fcd67a66` · [字段定义](../../DATASET.md)*
