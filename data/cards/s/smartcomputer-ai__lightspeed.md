# smartcomputer-ai/lightspeed

⭐ 282 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/smartcomputer-ai/lightspeed) · [官网](https://ls.bot/) · 组织维护

**在 Temporal 上运行大规模持久化 agent 舰队的基础设施**

用 Rust 编写的开源 agent 运行基础设施：将 agent 循环、上下文与会话状态作为 Temporal 上的持久化工作流运行，数据存于 Postgres（可选 S3），前端为 TypeScript/React。agent 按需借用附加的 VM/沙箱执行 shell 与文件操作，一个 worker 可管理数百个 agent，会话可跨周月存活并在重启后恢复。支持 OpenAI/Anthropic 及 OpenAI 兼容端点、MCP、子 agent、常驻 Bot 与定时/webhook 触发，核心采用事件溯源的确定性设计。从源码运行需 Rust 工具链、Node.js 24+、Docker Compose 与 protoc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness 作为轻量持久化工作流运行，agent 重启后存活、空闲时低成本
- OpenAI/Anthropic 及 OpenAI 兼容 provider（OpenRouter、DeepSeek、vLLM、Ollama）接入
- MCP 远程/stdio 服务器、子 agent 委派、Bot 联邦与调度触发
- 事件溯源确定性核心：重放会话日志并发出 effect intents，核心不做 I/O

## 适用场景

- 为数千用户运行个人助理而无需每人一台闲置 VM
- 协调 agent 组成自主软件工厂，连续数周构建、测试与评审功能
- 值守运维 agent：调查告警、提出修复并通过聊天回报
- 长时间运行的科研实验 agent，按需调度计算资源并监督进展

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Lightspeed is open-source infrastructure for running managed agent fleets as durable workflows.
> L23: Lightspeed's Rust core runs on Temporal today and stores
> L36: So, in Lightspeed, the harness (the agent loop, context, and session state) runs as a lightweight

## 星数曲线

```mermaid
xychart-beta
    title "smartcomputer-ai/lightspeed 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05"]
    y-axis "stars" 266 --> 283
    line [269, 267, 271, 274, 275, 276, 277, 278, 279, 280, 282]
```

2026-11-02 269 → 2026-12-05 282（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `16063b96818c` · [字段定义](../../DATASET.md)*
