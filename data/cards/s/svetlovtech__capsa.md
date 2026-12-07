# svetlovtech/capsa

⭐ 45 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**给 AI agent 的自托管记忆与知识库，经 MCP 供检索**

capsa 是自托管在 HelixDB 之上的 agent 记忆与知识库服务：以 OKF 格式的 markdown bundle（带 YAML frontmatter 的类型化概念与链接）为存储单元，通过 MCP（Streamable HTTP 或 stdio）向 agent 提供语义+关键词检索、整篇读取、带版本检查的写入与笔记整理队列。路径中不调用任何生成模型——一次检索即一次查询嵌入加排序；存储为明文，无加密设置；导入导出保持文件字节不变，避免锁定。当前 HelixDB 构建尚无有效 release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义+词法双模式检索，路径中无 LLM，仅一次查询嵌入调用
- OKF markdown 目录为知识库格式，capsa export 1:1 导回文件
- 经 MCP 服务，提供 Claude Code/Cursor/Claude Desktop 等客户端接入条目生成
- 单二进制+单 HelixDB 服务器，docker compose 一键启动

## 适用场景

- 让编码 agent 跨会话检索项目知识再作答
- 自托管管理团队/个人的 markdown 知识库供 agent 读取
- 把 Agent Skills 目录导入为可检索的记忆

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: **capsa** is a memory and knowledge base for AI agents over a HelixDB server you run yourself. It stores OKF (Open K
> L17: Two consequences. **OKF is the format:** a knowledge base is a directory of typed markdown — readable by agents, di
> L44: Every setting can also live in a `.env` file in the working directory (copy .env.example); **the file wins over the

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45]
```

2026-12-04 44 → 2026-12-07 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0989fc272fec` · [字段定义](../../DATASET.md)*
