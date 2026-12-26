# cogitator-ai/Cogitator-AI

⭐ 45 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/cogitator-ai/Cogitator-AI) · [官网](https://cogitator.app) · 组织维护

**自托管的 TypeScript LLM Agent 运行时框架**

一个运行在自有基础设施上的 TypeScript Agent 运行时：从单 Agent 与工具起步，可扩展到多 Agent 集群、持久化工作流、经 HTTP/MCP/A2A 提供服务。提供 Zod 类型化工具、权限引擎、OS/Docker/WASM 沙箱、带来源的记忆与 RAG、检查点恢复的持久运行，以及可视化调试的 Cogitator Studio。面向工程师，npm 包 `@cogitator-ai/core` 仅 7 个依赖，兼容 Claude Code 的规则、hooks、插件格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个模型提供商接入，改模型字符串即可切换
- 检查点与恢复机制：工作流重启或换机器后从上一步继续
- 兼容 Claude Code 的权限规则、hooks、子代理与插件格式
- MCP 双向、A2A 双向及 OpenAI 兼容 API 协议支持

## 适用场景

- 在自己的服务器上构建和运行带审批机制的 Agent 应用
- 构建可中断恢复的长时间运行数据处理工作流
- 给现有 Express/Next.js 项目添加带记忆与 RAG 的 Agent
- 用多 Agent 集群搭建流水线式内容生成或任务协作系统

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L22: Cogitator is a TypeScript runtime for LLM agents that runs on your own infrastructure. Start with one agent and a c
> L24: It works with 12 providers, from OpenAI, Anthropic and Google to local models through Ollama, and `@cogitator-ai/co

## 星数曲线

```mermaid
xychart-beta
    title "cogitator-ai/Cogitator-AI 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-20", "2026-12-26"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-27 43 → 2026-12-26 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `310925cd7cfd` · [字段定义](../../DATASET.md)*
