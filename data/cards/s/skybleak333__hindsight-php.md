# skybleak333/hindsight-php

⭐ 4 · PHP · MIT · 推送 2026-12-12 · [GitHub](https://github.com/skybleak333/hindsight-php) · 个人维护

**为 PHP/Laravel AI agent 接入 Hindsight 长期记忆服务器的客户端库**

面向 PHP 生态的 Hindsight 记忆服务器客户端：为 Laravel AI SDK agent 提供 Memory 中间件，回答前召回相关记忆、回答后存储对话；为 Laravel MCP 服务器提供记忆工具，为 Symfony AI 与 Neuron AI 提供接入；写入可经 Laravel 队列异步化并用同一操作 ID 防重复；提供 Hindsight::fake() 内存替身用于无服务器测试；方法命名与官方 Python/TypeScript 客户端一致。社区包，与 Hindsight 背后公司无关联；需 PHP 8.2+，agent 记忆功能需 PHP 8.3+。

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

- Memory 中间件在模型回答前召回、回答后存储，跨会话保留用户事实
- ->queue() 经队列 worker 重试，用同一操作 ID 避免重复写入
- Hindsight::fake() 提供内存替身，无需真实服务器即可测试
- 覆盖 banks、memories、knowledge banks、pages、webhooks 等全部 API 方法

## 适用场景

- 让 Laravel 客服 agent 记住用户套餐与偏好，跨会话延续上下文
- 给 Claude Desktop、Cursor 等 MCP 客户端按用户分配长期记忆
- 在 CI 中用 fake 客户端测试 agent 的召回与删除逻辑

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A PHP client for Hindsight, the open-source memory server for AI agents, and long-term memory for Laravel AI SDK age
> L22: - **Memory that waits out an outage.** With `->queue()`, the middleware and the Laravel retain tools hand writes to

## 星数曲线

```mermaid
xychart-beta
    title "skybleak333/hindsight-php 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-12-14 3 → 2026-12-15 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `12c83ef91195` · [字段定义](../../DATASET.md)*
