# rohitg00/agentmemory

⭐ 31,217 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的本地服务器**

以本地服务器形式运行的 agent 记忆层：通过 MCP、hooks、插件或 REST 捕获编码 agent 的决策与事件，经隐私过滤后以带版本的记忆存入本地数据目录，默认无需独立数据库；后续会话可在 token 预算内检索记忆并回溯来源，检索结合关键词与知识图谱，嵌入与重排为可选开关。内置 localhost 查看器用于搜索记忆、查看会话与对比修订，支持自托管 Docker 镜像、多种语言的客户端示例与跨机器迁移备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 通过 MCP/hooks/插件/REST 接入 20 余种编码 agent 客户端，支持自动捕获
- 默认本地优先存储，绑定 loopback，无需独立数据库
- 54 个 MCP 工具、6 资源、3 提示与 18 技能的个人注册表
- 提供 LongMemEval-S、LoCoMo、BEAM 等记忆基准测试结果

## 适用场景

- 让编码 agent 在新会话中回忆之前项目决策及其理由
- 多个 agent（如 Claude Code 与 Codex）共享同一项目记忆
- 自托管为团队提供带工作区 token 的记忆服务
- 跨语言 worker 通过 REST/MCP 共享记忆 ID 传递状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent, local-first memory for coding agents.
> L180: **MCP** lets an agent save and search on request. For **automatic capture**, enable the hooks or native plugin you
> L285:  Agents use hooks, MCP or REST to save decisions on one local server. Other sessions can recall them with sources.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30684 --> 31265
    line [30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098, 31117, 31129, 31145, 31184, 31202, 31217]
```

2026-12-03 30,732 → 2027-01-01 31,217（+485）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `aaf106db94a2` · [字段定义](../../DATASET.md)*
