# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-11-22 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**演示 Symfony AI 组件用法的示例应用**

基于 Symfony 8.1 的演示应用，展示 Symfony AI 各组件的用法：包含 11 个使用场景的聊天机器人界面，回答通过 HTTP 响应、Server-sent events（Turbo Streams）或 Mercure hub 推送三种方式到达浏览器；使用 PostgreSQL+pgvector 存储嵌入，内置 MCP 服务器（current-time 工具与 Movies MCP App）和 AI Mate 命令行助手。运行需要 OpenAI API Key、Docker 与 PHP >= 8.4，通过 git clone 与 composer install 安装。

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

- 11 个聊天使用场景，支持 HTTP/SSE/Mercure 三种答案推送方式
- PostgreSQL + pgvector 作为向量存储，含博客与电影两个示例数据集
- 内置 MCP 服务器与 MCP App，可用 MCP Inspector 测试
- AI Mate CLI 为编码 agent 提供 Symfony 专属工具

## 适用场景

- 学习 Symfony AI 组件的配置与使用方式
- 参考其向量存储与 RAG 检索的实现示例
- 在 IDE 中接入其 MCP 服务器进行测试

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L165: * You find eleven different usage scenarios in the upper navbar.

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-01 48 → 2026-12-04 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `18f67bff5661` · [字段定义](../../DATASET.md)*
