# CodeAbra/iai-personal-memory-engine

⭐ 940 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CodeAbra/iai-personal-memory-engine) · 个人维护

**为 AI 编码 agent 提供本地长期记忆的 MCP 服务器**

一个本地运行的 MCP 协议服务器，为 Claude Code 等 MCP 兼容 agent 提供长期记忆：逐字记录每次会话的每一轮，经闲置期嵌入、去重、加密、聚类与巩固，组织为情景、语义、程序化三层记忆模型，并在每次会话/回合开始时注入少量相关上下文。检索路径无 LLM 调用；夜间 REM 巩固通过用户已有的 Claude 订阅调用（可关闭）。数据以 AES-256-GCM 加密存储，无账号、无遥测。pip 安装或一键源码脚本安装，支持 macOS/Linux，Windows 为 beta。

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

- 三层记忆模型：情景（逐字片段）、语义（巩固归纳）、程序化（10 个行为参数）
- 本地无 LLM 检索路径，结合语义相似、图证据、时间与词法证据，返回 hits 与 anti_hits
- 记录以 AES-256-GCM 加密存储，无账号、无遥测、无跨机同步
- 15 个 MCP 工具覆盖召回、检索、捕获、矛盾处理与巩固

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 记住历史会话细节
- 跨会话保持个人偏好与工作方式上下文
- 本地加密存储对话记录，数据不出本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: A local server that speaks the MCP protocol and gives Claude, and any other
> L103: MCP tools work with any MCP-over-stdio client; automatic capture and context
> L139: The local, LLM-free recall path combines semantic similarity, graph evidence,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAbra/iai-personal-memory-engine 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 924 --> 941
    line [927, 926, 925, 926, 927, 928, 931, 933, 936, 935, 936, 940, 940]
```

2026-12-02 927 → 2027-01-01 940（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c7520bcd9501` · [字段定义](../../DATASET.md)*
