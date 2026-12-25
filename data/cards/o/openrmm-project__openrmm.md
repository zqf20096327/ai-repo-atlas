# openrmm-project/openrmm

⭐ 24 · Go · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/openrmm-project/openrmm) · [官网](https://openrmm.io) · 组织维护

**给 IT 管理员的自托管开源 RMM，带人工审批的 AI 助手**

一个自托管的远程监控与管理（RMM）平台：自带跨平台 Go agent、客户端-站点-agent 层级、RBAC、脚本库、监控检查与告警、定时任务与继承策略。AI 部分包括可接入任意 OpenAI 兼容端点（含本地模型）的工具调用聊天，模型读取设备状态并提议脚本/操作，每项变更须人工审批，附带 dry-run 预览与仅追加审计日志；另提供 MCP server 让外部 AI 以同样权限过滤与审批机制管理设备。支持 Docker Compose 部署，单副本架构，不支持 HA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天带 tool-calling，模型提议、人工审批后才执行变更
- BYO 模型：任意 OpenAI 兼容端点，含本地/私有模型
- MCP server 让 Claude/ChatGPT 等外部 AI 管理设备，带 OAuth 2.1
- 原生远程桌面/终端、MeshCentral、RustDesk 可插拔远程访问

## 适用场景

- MSP/IT 团队自托管管理客户设备并保留数据在自己服务器
- 用自然语言批量执行运维操作（如给一组设备装软件）
- 让外部 AI 客户端安全接入并受权限约束地管理设备群

## 场景标签

`AI 助手` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: An **open-source, self-hosted RMM** (Remote Monitoring & Management) with a
> L46: - **BYO AI model** — any OpenAI-compatible endpoint (OpenAI, Ollama, vLLM, …).
> L47: - **Classic RMM, too** — Client→Site→Agent hierarchy, RBAC users, script library

## 星数曲线

```mermaid
xychart-beta
    title "openrmm-project/openrmm 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 25
    line [11, 12, 13, 14, 15, 17, 16, 17, 18, 21, 22, 23, 24, 24]
```

2026-11-26 11 → 2026-12-25 24（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf533dd462df` · [字段定义](../../DATASET.md)*
