# hooosberg/AgentLimb

⭐ 107 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP AI agent 通过本地桥控制真实 Chrome 多标签页**

由 Chrome 扩展与本地 MCP 桥（127.0.0.1）组成的工具：让 MCP 客户端操控用户已登录的真实 Chrome，保留 cookies/会话/扩展，支持多标签页后台并发操作与多 profile 路由，提供 17 个原生工具（文件上传、网络抓包、控制台读取、JS 执行、无障碍树、批量操作）。侧面板可作聊天窗口，自动携带页面截图与元素 refs。零 npm 运行时依赖，仅用 Node 内置模块；安装与信任授权分阶段，30 分钟配对窗口授权首个接入的 AI。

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

- 多标签页后台并发控制，不抢占前台焦点
- 原生静默文件上传（无 OS 文件对话框）
- 多 Chrome profile 同时路由（browser 参数）
- 100% 本地运行，零遥测、零 npm 运行时依赖

## 适用场景

- 让 AI agent 操作我日常登录的 Chrome 完成内容发布
- 批量表单填写与多文件上传自动化
- 同时用多个 agent 控制不同 Chrome profile

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L88: ┌─────────────┐  stdio MCP   ┌──────────────────────┐  SSE (push)  ┌─────────────────────┐

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 81 --> 109
    line [83, 86, 90, 92, 94, 95, 96, 97, 98, 99, 101, 102, 103, 104, 105, 107, 107]
```

2026-11-24 83 → 2026-12-23 107（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a07b71251baf` · [字段定义](../../DATASET.md)*
