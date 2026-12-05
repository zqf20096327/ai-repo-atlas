# calebevans/mulder

⭐ 112 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**本地 DFIR MCP 服务器：让 AI 调查磁盘镜像、内存与流量证据**

面向数字取证与事件响应（DFIR）的 MCP 服务器：本地运行的取证工具可编目证据目录、从磁盘镜像/内存转储/网络抓包/事件日志提取记录、关联 Windows 登录与进程活动，每个案件带可搜索的 SQLite 数据库与工具调用审计日志。可作为 stdio MCP 服务器供客户端连接（Docker 或 uvx/PiP 原生安装），也可运行内置 agent 自主完成编目、提取、关联并输出 Markdown/HTML 报告，支持导出 IoC 与 ATT&CK Navigator 层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器以 stdio 运行，兼容支持本地 stdio 服务器的客户端
- 证据工具全部本地运行，案件数据含 SQLite 数据库与 JSONL 审计日志
- agent 调查要求结论引用已记录的工具调用，输出 Markdown/HTML 报告
- 支持导出 IoC 与 ATT&CK Navigator 层

## 适用场景

- 用 MCP 客户端连接后交互式调查磁盘镜像或抓包证据
- 对 Windows 事件日志与进程活动做关联分析
- 给自主 agent 一份证据目录，产出带出处的调查报告
- 调查结束后导出 IoC 与 ATT&CK 层用于威胁追踪

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: mulder is an MCP server for examining disk images, memory dumps, packet captures, and event logs.
> L14: ## Use as an MCP server
> L58: The full distribution includes an agent that catalogs evidence, extracts records, correlates events across systems,

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-05"]
    y-axis "stars" 92 --> 113
    line [98, 93, 102, 103, 106, 107, 108, 109, 110, 111, 112, 112]
```

2026-11-02 98 → 2026-12-05 112（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `efda42143a46` · [字段定义](../../DATASET.md)*
