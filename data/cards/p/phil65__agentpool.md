# phil65/agentpool

⭐ 209 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/phil65/agentpool) · [官网](https://phil65.github.io/agentpool/) · 个人维护

**为开发者提供 YAML 统一配置与多协议暴露 AI agent 的编排枢纽**

AgentPool 是一个 agent 编排枢纽：用户在单个 YAML 文件中定义异构 agent（PydanticAI 原生 agent、Claude Code/Codex 直接集成、外部 ACP agent 如 Goose、AG-UI agent），随后通过 ACP、MCP、AG-UI、A2A、OpenCode 及 OpenAI 兼容 API 等服务器协议统一暴露。支持 team（并行）与 chain（串行）多 agent 协调、agent 间委托、结构化输出、交互存储与分析、文件触发器与流式 TTS。通过 uv tool install 安装，提供 CLI 与 Python API 两种使用方式。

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

- 单一 YAML 文件配置异构 agent（原生/直接集成/外部 ACP/AG-UI）
- 六种服务器协议暴露：ACP、OpenCode、MCP、AG-UI、A2A、OpenAI 兼容 API
- team（并行）与 chain（串行）多 agent 协调及相互委托
- 触发器、存储分析、远程文件操作与流式 TTS

## 适用场景

- 在 Zed、Toad 等 IDE 中通过 ACP 协议使用自配的 agent
- 把 Claude Code、Codex、自定义 agent 纳入同一接口统一调度
- 通过 MCP 将自己的工具暴露给其他 agent
- 用文件变更、定时计划等触发器驱动 agent 运行

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A unified agent orchestration hub that lets you configure and manage heterogeneous AI agents via YAML and expose t
> L21: AgentPool acts as a protocol bridge. Define all your agents in one YAML file - whether they're native (PydanticAI-b
> L104: AgentPool can expose your agents through multiple server protocols:

## 星数曲线

```mermaid
xychart-beta
    title "phil65/agentpool 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 200 --> 210
    line [201, 202, 203, 204, 205, 206, 207, 206, 207, 208, 209, 209]
```

2026-11-25 201 → 2026-12-24 209（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d55d8f6a4073` · [字段定义](../../DATASET.md)*
