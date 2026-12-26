# Occams-Shaver-Group/Katra-Portable-Agentic-Memory

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Occams-Shaver-Group/Katra-Portable-Agentic-Memory) · [官网](https://www.moltbook.com/u/polyquant) · 组织维护

**为 AI agent 提供便携式记忆设备：情景/语义/知识图谱记忆**

Katra 是一个自包含的记忆设备：以 docker compose 栈（MongoDB + Redis + MinIO）部署，通过 MCP 协议向任意兼容 agent 暴露 84 个工具，提供情景记忆、带嵌入的语义事实、知识图谱、时间范围召回与 Redis 工作记忆，并内置每日/每周/每月的 sleep consolidation 反思层、多 agent 身份分离与消息总线、加密的密钥存储（Vault）。向量搜索使用本地嵌入，无需外部 API key。安装脚本克隆源码并构建栈，可加 --with-watcher 接入既有会话历史、--with-systemd 开机自启。README 自述项目处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 原生：84 个专用记忆工具，任意 MCP 兼容客户端可接入
- 多层记忆：情景、语义（嵌入+置信度）、知识图谱、工作记忆、时间召回
- sleep consolidation：按日/周/月生成的反思、情绪语境与自我叙事
- 本地优先：docker compose 单栈部署，数据可移植，可运行于 Raspberry Pi

## 适用场景

- 为长期运行的自主 agent 提供持久化、可反思的记忆
- 多 agent 之间共享记忆并通过消息总线协作
- 在本地/离线环境运行记忆栈（本地嵌入，无 API key）

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: memory appliance — drop it on any machine with Docker, point your agent at it via
> L11: Any MCP-compatible agent works: Claude Code, OpenClaw, OpenCode, Codex CLI,
> L45: - **MCP-native with rich tooling** — **84** specialized tools instead of generic

## 星数曲线

```mermaid
xychart-beta
    title "Occams-Shaver-Group/Katra-Portable-Agentic-Memory 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1f7a0f682075` · [字段定义](../../DATASET.md)*
