# Nukumori-0741/mcpscope

⭐ 4 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Nukumori-0741/mcpscope) · 个人维护 · 中文 README

**给 AI 客户端的 MCP 服务器做检查、监控与管控的 CLI**

以单个 Go 静态二进制形式提供的 MCP 服务器运维工具：扫描本机各客户端配置文件中的 MCP 服务器，通过真实 MCP 协议（JSON-RPC 握手）做健康检查与延迟测量，记录工具调用帧，支持策略拦截（deny/allow 通配规则）、工具面基线与漂移检测、风险评级、备份恢复、Prometheus 指标导出与 HTML 报告。本地运行，无遥测、无账号；退出码区分故障类型，可嵌入 CI。安装方式为 go install 或安装脚本，不依赖 Node/Docker。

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

- 扫描 14+ 种客户端配置（Claude Code/Cursor/VS Code/Codex 等）并统一解析
- 通过真实 JSON-RPC 握手做健康检查、延迟基准与失败分类
- proxy 在 agent 与服务器之间记录每帧并可在调用到达服务器前拒绝
- 工具面指纹基线检测新增/删除/描述篡改，CI 中以退出码 3 阻断

## 适用场景

- 接入十几个 MCP 服务器后排查哪个挂了、哪个慢
- 阻止 MCP 服务器调用 shell_exec 等敏感工具
- 在 CI 中检测服务器更新带来的工具面漂移
- 导出工具调用审计日志满足合规需要

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L25: It launches every server, handshakes over the real MCP protocol, and tells you
> L93: `mcpscope proxy` sits between your agent and the server. It records every frame

## 星数曲线

```mermaid
xychart-beta
    title "Nukumori-0741/mcpscope 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `fc32147c304f` · [字段定义](../../DATASET.md)*
