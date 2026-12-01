# MohitGoyal09/AgentForge

⭐ 67 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/MohitGoyal09/AgentForge) · [官网](https://pypi.org/project/agentforge-harness/) · 个人维护

**给 AI harness 工程学习者的终端编码 agent 教学框架**

用 Python 编写的终端编码 agent harness，围绕 agent loop、工具注册、上下文管理、审批与安全、hooks、MCP、子代理、持久化等 harness 核心关注点组织，用于学习现代编码 agent 的结构。提供 Rich 终端 UI、快照/检查点/事件日志、会话导出与恢复、plan/build 模式。v1 重点在打包、文档、工具可靠性与安全基线；Skills v2、确定性回放、本地评测等为后续计划。支持 OpenRouter、OpenAI、Anthropic 及自定义 OpenAI 兼容提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合 ReAct/function-calling 的 agent loop，带流式输出与类型化工具调用
- 安全层：secret 脱敏、输出卫生、提示注入边界、6 种审批模式
- MCP 外部工具接入与只读子代理的有界委托
- 会话快照、检查点、事件日志与 JSON/HTML/markdown 导出

## 适用场景

- 学习编码 agent 的 loop、工具注册与上下文组装机制
- 为终端编码 agent 配置审批策略与密钥脱敏
- 通过 MCP 服务器为 agent 扩展外部工具
- 用 hooks 观察和响应 agent 生命周期事件

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L15: AgentForge is a terminal-based AI coding-agent harness built in Python for learning how modern coding agents are st
> L39: The project currently supports OpenRouter, OpenAI, Anthropic, and custom OpenAI-compatible model providers, plus st
> L43: This repository is intended as a learning lab for AI harness engineering.

## 星数曲线

```mermaid
xychart-beta
    title "MohitGoyal09/AgentForge 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-12-01"]
    y-axis "stars" 61 --> 68
    line [62, 63, 64, 62, 65, 66, 67, 67]
```

2026-10-29 62 → 2026-12-01 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `75964dedf712` · [字段定义](../../DATASET.md)*
