# arcships/dim

⭐ 714 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**插件化通用 agent 运行时：事件驱动 Timeline 驱动 agent 行动**

Dim 是一个通用 agent 范式的实现：事件驱动的 Timeline 连接 agent 的感知与行动，运行时完全由插件构成，插件可用 Rust、TypeScript 或 Python 编写，为 agent 提供新动作与使用时机描述。Rust alpha 版本支持在会话中让 agent 为自己编写 TypeScript 工具插件并在同会话内热加载。以 CLI 为主要客户端，支持 Web 工作区、ACP/MCP 协议接入，通过 Aimux 连接 OpenAI、Anthropic、Gemini 等模型协议。安全上提供 read-only 模式、进程隔离与默认禁用的项目级插件。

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

- 事件驱动 Timeline：分支按序提交事实，重启后可恢复状态
- 全插件运行时：Rust/TypeScript/Python 插件提供动作与跨语言服务调用
- agent 可在会话内为自己编写并热加载工具插件
- 支持 ACP、MCP 协议与多种模型协议（经 Aimux）

## 适用场景

- 在终端中用自然语言驱动 agent 探索和修改代码仓库
- 通过插件为 agent 扩展新能力与领域词汇
- 用只读模式让 agent 做安全的代码调查

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L11: An event-driven Timeline connects what an agent senses to what it does next. The runtime is built entirely from plu
> L79: |Model providers|Aimux connects the harness to OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 677 --> 717
    line [680, 681, 682, 683, 682, 683, 686, 688, 690, 692, 693, 694, 696, 709, 714, 714]
```

2026-12-05 680 → 2027-01-02 714（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `78a33bb5f1e5` · [字段定义](../../DATASET.md)*
