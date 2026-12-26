# arcships/dim

⭐ 696 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**事件驱动时间线驱动的通用 agent 运行时与 CLI**

Dim 提供一个以事件驱动 Timeline 和全插件化运行时为核心的通用 agent 范式：Rust/TypeScript/Python 插件可为 agent 注册新动作与使用说明，agent 可在会话内自我编写并热加载工具。以终端 CLI、Web 工作区和可嵌入库形式提供，经 Aimux 接入 OpenAI/Anthropic/Gemini 及兼容端点，支持 ACP 与 MCP 协议、只读权限模式、分支会话与离线数据迁移。安装需 Node 22+/npm，源码开发需 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust/TypeScript/Python 插件可跨语言注册动作与信号指南
- 会话内自写工具插件、编辑后同会话热重载
- Aimux 接入 OpenAI Chat/Responses、Anthropic Messages、Gemini 及兼容端点
- 只读权限模式、进程隔离与项目级插件默认禁用的安全机制

## 适用场景

- 在终端中让 agent 探索代码库并做只读调研
- 让 agent 在会话内为自己编写并加载 TypeScript 工具
- 通过 ACP/MCP 将 agent 会话接入现有客户端与工具服务器

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L79: |Model providers|Aimux connects the harness to OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 679 --> 697
    line [680, 681, 682, 683, 682, 683, 686, 688, 690, 692, 693, 694, 696]
```

2026-12-05 680 → 2026-12-26 696（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `40b2a2329739` · [字段定义](../../DATASET.md)*
