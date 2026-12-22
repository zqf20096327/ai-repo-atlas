# saidtech-forge/ai-provider-router

⭐ 4 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/saidtech-forge/ai-provider-router) · 个人维护

**本地 AI 账户路由网关：一个端点自动切换多账户并故障转移**

在本地运行的 AI 提供商路由器：所有工具指向一个 loopback 端点，路由器为每个请求按模型构建账户链，遇到限额、错误或超时自动换用下一账户，并在仪表盘与 CLI 中记录每次切换。凭据存于操作系统凭据存储，不经数据库、不带遥测。提供 Windows 安装包与 uv 安装方式，带托盘常驻服务、账户管理/池排序 CLI 命令与可回滚的客户端配置工具。要求 Python 3.12+；Gemini 计划不被支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型构建账户链，限额/错误/超时自动切换并通知
- 凭据存 OS 凭据存储，网关仅监听 loopback，无遥测
- 仪表盘 Clients 页可为 opencode/Continue/Claude Code 自动配置并支持回滚
- 提供 Windows 安装包与 uv tool install 两种安装方式

## 适用场景

- 多个订阅/API 账户统一走一个本地端点
- 工具遇到限额或错误时自动换到备用账户
- 为 Claude Code、opencode 等客户端集中配置与回滚

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **AI provider auto swap**: one local endpoint for all your AI accounts. Point any tool at
> L7: `http://127.0.0.1:8787`; the router picks the account that serves the model, swaps on limits,
> L29: The router keeps a list of accounts, what each lists, its limits and its state. For every request

## 星数曲线

```mermaid
xychart-beta
    title "saidtech-forge/ai-provider-router 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2803140818dd` · [字段定义](../../DATASET.md)*
