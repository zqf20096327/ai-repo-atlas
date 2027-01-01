# mtrnix/metronix-memory

⭐ 109 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mtrnix/metronix-memory) · [官网](https://mtrnix.com) · 个人维护

**自托管的 AI agent 记忆服务器：为 agent 提供持久记忆与混合检索**

自托管记忆基础设施：将文件与 SaaS 知识摄入为可检索内容，用 dense+SPLADE sparse+Neo4j 图上下文混合检索，按 workspace/agent 范围存储事实与偏好，并检测过期或冲突记忆。通过 MCP 服务器对接 Claude Desktop、Cursor、VS Code 等客户端，另提供 REST 与 OpenAI 兼容 API。Docker Compose 一键部署，要求 ≥6 GB RAM 与约 20 GB 磁盘；README 注明基准数字为 directional（N=1）且运行文件未随仓库提交。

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

- MCP 记忆服务器 + REST/OpenAI 兼容 API 的统一接入面
- dense+SPLADE sparse+Neo4j 图上下文的混合检索，带来源引用
- workspace 与 agent 范围的记忆隔离，多 agent 共享后端不串记忆
- quickstart 脚本自动生成密钥、起栈、跑端到端冒烟测试

## 适用场景

- 让 agent 跨会话记住事实、偏好与项目上下文
- 多 agent 共享一个自托管记忆后端且互不泄露
- 把文件与 SaaS 知识接入 agent 的知识检索

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: Metronix is self-hosted memory infrastructure for AI agents: ingest files and SaaS knowledge, retrieve with dense + 
> L19: - **One integration surface** — MCP memory server today; REST and OpenAI-compatible APIs when you need them

## 星数曲线

```mermaid
xychart-beta
    title "mtrnix/metronix-memory 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-30", "2027-01-01"]
    y-axis "stars" 106 --> 110
    line [107, 108, 109, 109]
```

2026-12-03 107 → 2027-01-01 109（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `65ddf53622ca` · [字段定义](../../DATASET.md)*
