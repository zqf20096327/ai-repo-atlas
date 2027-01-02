# MarimerLLC/rockbot

⭐ 41 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**全天候运行的云端个人 AI agent，凭据与沙箱隔离**

以个人为中心运行的自主 AI agent：通过 MCP 服务器读写邮件、日历、文件等服务，与其他 agent 经 A2A 协作，运行定时任务与文件监视。关键机制包括：凭据全部由独立 bridge 容器持有（模型永不接触密钥）、模型生成代码只在无外网沙箱容器中执行、审批门与预算以代码形式约束。以三容器 Docker Compose 部署，提供 CLI 与 Web UI 两个客户端，支持 Anthropic 与任意 OpenAI 兼容端点，含模型别名、重试与 fallback 链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- bridge 容器集中持有全部凭据，agent 无凭据运行
- 模型生成代码仅在无网络的沙箱容器执行
- 模型别名、错误重试与 fallback 链，按调用记录用量与费用
- 后台运行与定时任务，带并发上限与排队机制

## 适用场景

- 让 agent 全天候代管邮件、日历与文件操作
- 通过 MCP 接入自有服务并按审批门控制敏感动作
- 配置多个模型别名与 fallback 控制调用成本

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L22: - **Safety boundaries are code, not prompts:** the approval gate, budgets and the sandbox.
> L26: reads and writes. It runs as a handful of containers with Docker Compose or on Kubernetes, and

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-04 40 → 2027-01-02 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3a4e8e43ffd6` · [字段定义](../../DATASET.md)*
