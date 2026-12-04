# RichmondAlake/memorizz

⭐ 801 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/RichmondAlake/memorizz) · [官网](https://github.com/RichmondAlake/memorizz) · 个人维护

**给 AI agent 加持久记忆层的 Python 框架**

MemoRizz 是连接持久记忆、模型、提示与推理的 Python 框架，提供情景/语义/程序/短期/共享五类记忆的存储与检索，支持 MongoDB、Oracle、Notion 及本地文件系统等存储后端，并按 agent/用户/会话隔离记忆。提供 MemAgent 构建持久化 agent、CLI、本地 Web UI 与 MCP server 接口；可作 Codex 与 Claude Code 的记忆插件；内置持续学习循环将成功流程沉淀为可复用技能，并支持微调记忆用的小模型。要求 Python 3.10+，源码采用 PolyForm Noncommercial 1.0.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类记忆管理：情景/语义/程序/短期/共享
- 支持 MongoDB、Oracle、Notion 与本地文件系统存储后端
- 可安装为 Codex 与 Claude Code 的记忆插件
- 持续学习循环将工具工作流沉淀为可复用技能

## 适用场景

- 让跨会话运行的 agent 记住历史交互与偏好
- 为编码 agent（Codex/Claude Code）共享项目记忆
- 把文件和文件夹变成可语义检索的知识库
- 多个 agent 之间共享工作区并协作分工

## 场景标签

`Agent 记忆` `语义搜索` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memorizz is a Python framework that connects persistent memory, models, prompts,
> L53: Build persistent agents with `MemAgent` and `MemAgentBuilder`. Choose
> L104: MemoRizz is also a plugin for Codex and Claude Code. The agent starts each

## 星数曲线

```mermaid
xychart-beta
    title "RichmondAlake/memorizz 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 774 --> 803
    line [777, 779, 776, 782, 787, 788, 789, 790, 791, 792, 791, 794, 795, 798, 801, 801]
```

2026-11-01 777 → 2026-12-04 801（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `966dbe0f6b22` · [字段定义](../../DATASET.md)*
