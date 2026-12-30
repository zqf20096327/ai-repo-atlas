# IvanSkainet/arena-agent

⭐ 13 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/IvanSkainet/arena-agent) · [官网](https://github.com/IvanSkainet/arena-agent#readme) · 个人维护

**给 AI agent 的本机自动化桥：单进程单端口执行命令/文件/浏览器/桌面**

一个本地运行的自动化桥接服务，把命令执行、文件读写、网页读取、持久记忆、后台任务、浏览器（CDP）控制与桌面输入统一在单一 token 鉴权进程中，通过 REST、MCP server/client、WebSocket/SSE 与配套浏览器扩展对外暴露。浏览器扩展让普通 ChatGPT/Claude/Gemini 对话触发本地工具。默认 cautious 配置用首词白名单限制 shell；owner-shell 配置无白名单，作者明示其 denylist 不构成安全边界。面向本地使用并需远程访问的开发者/运维者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程统一 REST + MCP + WebSocket/SSE + 浏览器扩展传输层
- agent 运行时可用 custom.create 自行编写新工具并持久化
- 内置 dashboard Web UI、Tailscale/Cloudflare/ZeroTier 统一远程隧道门面
- 两级安全配置（cautious 白名单 / owner-shell）与沙箱 blocklist

## 适用场景

- 让本地 AI agent 安全地执行命令和读写文件
- 通过浏览器扩展让普通聊天对话触发本机工具
- 用 CDP 驱动真实浏览器做自动化操作
- 接入外部 MCP 服务器扩展 agent 能力

## 场景标签

`浏览器自动化` `GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local automation bridge for AI agents — one process, one port, full control of your machine.**
> L71: Arena is already a harness: one runtime that unifies sensors (screenshot,
> L100: - **Protocol-agnostic.** REST, MCP, WebSocket/SSE events, and a browser extension

## 星数曲线

```mermaid
xychart-beta
    title "IvanSkainet/arena-agent 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-01 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef6abfcc36f5` · [字段定义](../../DATASET.md)*
