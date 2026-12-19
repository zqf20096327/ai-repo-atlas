# phil65/agentpool

⭐ 208 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/phil65/agentpool) · [官网](https://phil65.github.io/agentpool/) · 个人维护

**用 YAML 统一配置并编排多类 AI agent 的协议桥**

AgentPool 是一个 agent 编排枢纽：用户在单个 YAML 文件中定义异构 agent（基于 PydanticAI 的原生 agent、Claude Code/Codex 等直接集成、外部 ACP agent、AG-UI agent），随后通过 ACP、MCP、AG-UI、OpenCode 或 OpenAI API 兼容服务对外暴露，支持并行 team、顺序 chain、委托与跨 agent 通信。附带 CLI（run/serve-*/watch/history）与 Python API，提供结构化输出、交互存储分析、文件抽象、触发器与流式 TTS。安装方式为 uv tool install（PyPI 发布）。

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

- 单一 YAML 配置异构 agent 并通过 ACP/MCP/AG-UI/OpenCode 多协议暴露
- OpenAI API 兼容 serve-api 可作为 drop-in 替换端点
- agent 间支持并行 team、顺序 chain 与委托协作
- 交互存储与按模型分组的统计分析 CLI

## 适用场景

- 在 Zed/Toad 等 IDE 中接入多个不同协议的 agent
- 让多个 agent 组成流水线互相委托协作
- 把私有 agent 以 OpenAI API 兼容方式提供调用

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A unified agent orchestration hub that lets you configure and manage heterogeneous AI agents via YAML and expose t
> L21: AgentPool acts as a protocol bridge. Define all your agents in one YAML file - whether they're native (PydanticAI-b
> L104: AgentPool can expose your agents through multiple server protocols:

## 星数曲线

```mermaid
xychart-beta
    title "phil65/agentpool 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 199 --> 209
    line [200, 201, 202, 203, 204, 205, 206, 207, 206, 207, 208, 208]
```

2026-11-20 200 → 2026-12-19 208（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e27ddd26cd74` · [字段定义](../../DATASET.md)*
