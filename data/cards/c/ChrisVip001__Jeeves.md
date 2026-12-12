# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**通用 Agent 运行时平台，首个产品为个人助理**

用 Rust 实现的 Agent Runtime 与 Harness 平台：Core 层统一管理协议、状态、安全、工具、记忆、验证、规划与评测，执行模式和能力包以插件方式接入。首个产品是基于该引擎的 jeeves 个人助理，支持自然语言下任务、中断恢复、交付回执与人工审批，提供 CLI、桌面、Web 工作台、iOS PWA 与 Go 网关等形态。托管版经 Go 网关登录，自托管用 just local-up 启动并需自行连接模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core/Execution/Capabilities/Profiles/Products 分层架构，能力包可插拔
- 26 个内置工具（15 常开、11 开关控制）并支持接入 MCP 服务器
- 任务回执、审批流与全局紧急停止等安全机制
- 确定性评测与 replay evals 作为发布门槛，judge 评估回答质量

## 适用场景

- 用自然语言委派耗时数天的长期任务并跟踪交付
- 通过 Feishu 聊天卡片审批和收发任务消息
- 在私有 Git worktree 中运行编码任务并整合子任务结果
- 自托管个人助理，本地管理日历、邮件与记忆

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: Jeeves is a general-purpose Agent Runtime and Harness platform. One Core owns the protocol, state, security, tools, 
> L13: |Core|Shared protocol, state, security, tools, memory, context, verification, planner, harness, runtime and eval|
> L17: |Products|CLI, desktop, web workbench, channels, browser worker and the Go agent server|

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 45 --> 119
    line [112, 94, 51, 53, 59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-19 112 → 2026-12-12 112（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f8c74f792520` · [字段定义](../../DATASET.md)*
