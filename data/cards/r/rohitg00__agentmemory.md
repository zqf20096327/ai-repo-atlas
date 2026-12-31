# rohitg00/agentmemory

⭐ 31,202 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的本地服务器**

一个本地优先的记忆服务器：编码 agent 通过 hooks、MCP 或 REST 把决策保存到同一台本地服务器，其他会话可按 token 预算召回并回溯到来源。默认无需独立数据库，绑定 loopback，关键词与知识图谱混合检索，嵌入与外部重排为可选；提供查看器浏览记忆与会话历史、54 个 MCP 工具、TypeScript/Python/Go/Rust worker 示例，以及 Docker 镜像与源码构建路径。适配 Claude Code、Codex、Cursor 等约二十个客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- hooks/MCP/REST 三种接入方式，支持约 20 个编码 agent 客户端
- 本地优先存储，默认无需独立数据库，绑定 loopback
- 记忆带版本与来源回溯，附本地查看器
- 内含 LongMemEval-S、LoCoMo 等基准结果与可复现研究报告

## 适用场景

- 在 Claude Code 中保存项目决策，次日换 Codex 接手时召回
- 多 agent 团队共享同一项目的记忆库
- 自托管本地记忆服务，避免记忆文本外发到云端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent, local-first memory for coding agents.
> L175: **MCP** lets an agent save and search on request. For **automatic capture**, enable the hooks or native plugin you
> L280:  Agents use hooks, MCP or REST to save decisions on one local server. Other sessions can recall them with sources.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 30650 --> 31252
    line [30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098, 31117, 31129, 31145, 31184, 31202]
```

2026-12-02 30,700 → 2026-12-31 31,202（+502）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `89f85923c6c1` · [字段定义](../../DATASET.md)*
