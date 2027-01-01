# Azzurroooo/rind

⭐ 18 · JavaScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Azzurroooo/rind) · [官网](https://rindai.dev) · 个人维护 · 中文 README

**把文件夹变 agent 的轻量多智能体协作 CLI 与多端客户端**

Rind 是一个自托管的编码 agent 运行时与多 agent 协作系统：每个工作区（文件夹）承载一个 agent，通过 RIND.md 固定指令、技能与文件上下文工作，支持 lead 分派、并行实现/测试/评审的团队结构。采用按需加载的 Worker 架构——会话历史持久在磁盘文件，空闲时释放执行容器与模型客户端，无需数据库服务。提供 CLI、桌面端、Web、移动 App 共享同一运行时，并可通过网关接入 Telegram/Discord/Slack/飞书，支持 rind run 用于脚本与 CI。需要 Node.js 18+。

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

- 文件夹即 agent：工作区提供文件上下文、RIND.md 常驻指令与可复用技能
- 按需加载架构：会话历史存于磁盘，空闲释放执行容器，无需数据库
- CLI/桌面/Web/移动多端共享同一运行时，Team Agents Management 在 CLI 0.10.0 提供
- 网关接入 Telegram、Discord、Slack、飞书，支持 CI 非交互运行

## 适用场景

- 为开发/测试/评审角色组建可并行工作的 agent 团队
- 在脚本和 CI 流水线中非交互运行 agent 任务
- 通过 Telegram/Discord/Slack/飞书远程操控主机侧 agent
- 在手机上继续电脑上运行的会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L44: Rind separates lasting context from temporary execution. Conversation history lives in files on disk, not only in a
> L71: Rind supports OpenAI account sign-in alongside API-key connections to OpenAI, Anthropic, Google, DeepSeek and other
> L82: npm install -g @rind-ai/cli

## 星数曲线

```mermaid
xychart-beta
    title "Azzurroooo/rind 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0acba527f9b7` · [字段定义](../../DATASET.md)*
