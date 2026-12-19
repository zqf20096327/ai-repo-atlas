# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-12-13 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**Symfony AI 组件的演示应用：跑通聊天机器人等 11 个用例**

基于 Symfony 8.2 的演示应用，用于展示 Symfony AI 组件的用法。包含 11 个使用场景，覆盖聊天机器人（HTTP 响应、Turbo Stream SSE、Mercure 推送三种答案回传方式）、基于 PostgreSQL+pgvector 的向量存储检索、MCP 服务器与 MCP App，以及为编码 agent 提供 Symfony 知识的 AI Mate CLI。需要 OpenAI API Key 与 Docker 环境，通过 git clone 后 composer install 并 symfony serve 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个使用场景的聊天机器人演示，支持 HTTP/SSE/Mercure 三种流式回传
- PostgreSQL + pgvector 向量存储与 Doctrine 嵌入监听器
- 内置 MCP 服务器（current-time 工具与 Movies MCP App）
- AI Mate CLI 为编码 agent 提供 Symfony 项目知识

## 适用场景

- 学习 Symfony AI 组件的配置与用法
- 本地运行聊天机器人并观察工具调用与流式输出过程
- 用 MCP Inspector 测试 MCP 服务器与工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L167: * You find eleven different usage scenarios in the upper navbar.

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-20 48 → 2026-12-19 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `58b42eda998e` · [字段定义](../../DATASET.md)*
