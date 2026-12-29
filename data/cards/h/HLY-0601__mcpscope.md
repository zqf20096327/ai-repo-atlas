# HLY-0601/mcpscope

⭐ 4 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HLY-0601/mcpscope) · 个人维护

**一条命令巡检与管控 AI 客户端所连 MCP 服务器的 CLI**

面向在编辑器/客户端中接入多个 MCP 服务器的开发者：扫描 9 类客户端配置文件，以真实 MCP 协议（JSON-RPC initialize/tools/list/ping）启动并握手服务器，输出健康状态、延迟与错误分类；提供 baseline 指纹检测工具面漂移、proxy 中间人拦截记录与策略拒绝（--deny/--allow/--policy）、UI 仪表盘与自包含 HTML 报告。单二进制、零依赖、本地运行、无遥测；proxy 仅支持 stdio 服务器，漂移检测不比较 schema。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scan/doctor 对 9 类客户端配置做发现与真实协议握手探测
- proxy 在调用到达服务器前按策略拒绝并记录 NDJSON 帧
- baseline 工具面指纹检测新增/删除/描述篡改，可在 CI 中以退出码阻断
- 单 Go 二进制约 5 MB，无 Docker/Node 依赖，支持 Windows

## 适用场景

- 排查哪个 MCP 服务器挂掉、变慢或启动失败
- 在 agent 运行 MCP 服务器前拦截危险工具调用
- CI 中检测 MCP 服务器静默更新带来的工具面变化
- 统计各服务器工具调用量、错误率与延迟

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L25: It launches every server, handshakes over the real MCP protocol, and tells you
> L41: `mcpscope` is the missing `top`, `curl` and `git diff` for that layer.

## 星数曲线

```mermaid
xychart-beta
    title "HLY-0601/mcpscope 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `8bcc0ff9232f` · [字段定义](../../DATASET.md)*
