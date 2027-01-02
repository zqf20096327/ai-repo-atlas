# mario-andreschak/FLUJO

⭐ 678 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mario-andreschak/FLUJO) · [官网](https://try.flujo.com.co) · 个人维护

**给开发者和用户的本地多 Agent 编排桌面应用**

FLUJO 提供一个统一入口：发送消息给 AI、查看执行过程、在需要人工时回来处理。核心机制包括图式化的 Agent Builder（可从自然语言或流程图构建 agent）、基于 MCP 的 Apps 连接外部程序、支持定时/文件变更/HTTP 触发的 Automations、跨机器链接的 Machines，以及可视化调试器逐步暂停检查 AI 输入。数据保留在本机，支持多用户工作区与协作编辑。提供桌面应用与 npx 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MCP 协议连接外部程序（Apps）作为 agent 工具
- 可视化调试器可在每个步骤暂停检查 AI 输入
- 支持定时、文件变更、地址调用等自动化触发
- 多机协作：跨机器发送任务并同步部分配置

## 适用场景

- 把常用工作流程封装为可复用的 agent
- 让 agent 在文件或网站变化时自动启动任务
- 通过 MCP 让 agent 调用其他程序的工具
- 团队共享 agent 与工作区并追踪变更版本

## 场景标签

`多智能体` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: If no AI is connected yet, the same page helps you sign in with ChatGPT, connect Claude or Google, enter a provider
> L38: An app lets an agent work with another program. Open **Apps**, choose **Add an app**, and say what you need or past

## 星数曲线

```mermaid
xychart-beta
    title "mario-andreschak/FLUJO 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 676 --> 680
    line [677, 678, 677, 678, 679, 678, 677, 678, 678]
```

2026-12-03 677 → 2027-01-02 678（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3a834f635324` · [字段定义](../../DATASET.md)*
