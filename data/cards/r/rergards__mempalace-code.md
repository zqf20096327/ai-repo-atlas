# rergards/mempalace-code

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rergards/mempalace-code) · [官网](https://pypi.org/project/mempalace-code/) · 个人维护

**给编码 AI 的本地长期记忆：索引代码库供 MCP 智能体跨会话检索**

将代码库、架构决策、会话导出与手动存储的上下文一次性索引到本地向量库与时序知识图谱（SQLite），通过 29 个 MCP 工具供支持 MCP 的智能体检索、存储与遍历；提供 minimal/kg/code/notes/full 多档 profile 控制工具面，支持 Claude Code、Codex CLI、Cursor、Windsurf 等客户端的 JSON 配置接入。一次下载嵌入模型后索引与检索全部在本地完成，无需 API key、云服务或订阅；支持按提交自动重挖、跨项目检索与共享只读搜索服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个 MCP 工具，minimal 等 profile 可裁剪工具面
- 带有效期窗口的时序知识图谱与本地向量检索
- 读取 Claude Code/Codex/Gemini CLI/ChatGPT 导出等多种会话格式
- 多语言 AST/自适应分块的代码挖掘（Python/TS/Go/Rust/Java 等）

## 适用场景

- 让编码智能体跨会话记住架构决策与调试经验
- 多项目间检索 auth 等跨仓库模式
- 把散落在设计文档与会话日志中的 why 索引成可检索记忆
- 本地离线环境下为智能体提供持久上下文

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L18:  29 MCP Tools Any MCP-capable agent search, store, traverse · static profiles
> L183: You write code. You make decisions. You debug things. Between sessions, all that context vanishes.
> L185: mempalace-code **indexes it once** into a local vector store, then an MCP-capable AI can retrieve it in millisecon

## 星数曲线

```mermaid
xychart-beta
    title "rergards/mempalace-code 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-24 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `be445199f843` · [字段定义](../../DATASET.md)*
