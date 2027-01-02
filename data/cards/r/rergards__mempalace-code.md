# rergards/mempalace-code

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rergards/mempalace-code) · [官网](https://pypi.org/project/mempalace-code/) · 个人维护

**给编程 AI agent 提供本地长期记忆：索引代码库跨会话检索**

面向编码场景的本地优先 AI 记忆工具：将代码结构分块、架构事实、对话/日志导出、手动存储的笔记一次性索引进本地向量库与 SQLite 时序知识图谱，通过 MCP 服务器向支持 MCP 的 agent 暴露 29 个检索/存储/遍历工具，并提供 --profile 参数裁剪工具面以降低 token 开销。一次下载嵌入模型后索引与搜索完全离线，无需 API key 或云服务；支持 Claude Code、Codex CLI、Cursor 等客户端接入及 Agent Plugins 1.0 插件包分发。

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

- 29 个 MCP 工具，支持 --profile=minimal/kg/code/notes/full 裁剪工具面
- 带有效期窗口的时序知识图谱与本地向量检索
- 解析 Claude Code/Codex CLI/Gemini CLI JSONL、ChatGPT 导出、Slack JSON 等对话格式
- 跨项目检索（Cross-Project Tunnels）与项目作用域搜索

## 适用场景

- 让编码 agent 跨会话记住架构决策与调试过程
- 降低 agent 反复读仓库的 token 开销
- 把散落的对话日志变成可语义检索的知识库
- 在无网/无云环境下本地管理 AI 会话记忆

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L18:  29 MCP Tools Any MCP-capable agent search, store, traverse · static profiles
> L149: - **Claude Code** — `claude mcp add --scope user mempalace-code -- "$MEMPALACE_MCP"`
> L185: mempalace-code **indexes it once** into a local vector store, then an MCP-capable AI can retrieve it in millisecon

## 星数曲线

```mermaid
xychart-beta
    title "rergards/mempalace-code 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-03 24 → 2027-01-02 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `657ec7be32e6` · [字段定义](../../DATASET.md)*
