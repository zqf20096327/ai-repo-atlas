# ZhangShenao/harness9

⭐ 158 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**Go 服务中嵌入的本地优先 Agent 运行时 SDK**

以 Go SDK（go get /v2）、harness9-server（HTTP/SSE）与 macOS 桌面应用三种形态提供工具调用 Agent 循环：流式事件、context 取消、工具超时与并发工具执行，工具错误以 observation 回传给模型自动重试。内置 SQLite 会话持久化与摘要压缩、跨会话记忆（SQLite+FTS5）、规划模块、子 Agent 委派、MCP 集成（.mcp.json）、OpenTelemetry 可观测性导出、风险分级的人工审批。公共 SDK 无沙箱选项，本地运行 bash 与文件工具；桌面应用可将 bash 经 Docker 或 Seatbelt 路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可嵌入 Go 服务的显式 Agent 循环（Agent、Run/RunStream、NewFuncTool 自定义工具）
- SQLite 会话持久化与 LLM 摘要压缩（80% 阈值）、跨会话长期记忆
- MCP 服务器经 .mcp.json 接入，OpenTelemetry spans+metrics 与 Langfuse/Grafana/Jaeger 导出器
- 三种运行入口：Go SDK、HTTP/SSE server（Linux/macOS 预编译二进制）、macOS 桌面应用

## 适用场景

- 在自己的 Go 服务里内嵌一个可控制取消与超时的工具调用 Agent
- 通过 HTTP/SSE 让任意 Web 客户端创建、订阅和取消运行
- 本地工作区场景下用桌面应用审查 Plan/Diff 并审批命令

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10:  An explicit, embeddable Agent loop for Go services.
> L17: harness9 embeds a tool-calling Agent loop in your own Go service, with streaming events, `context` cancellation, to
> L37: |**Three ways to run**|The Go SDK, the `harness9-server` HTTP/SSE service, and a macOS desktop app. OpenTelemetry t

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 155 --> 159
    line [156, 158]
```

2026-12-18 156 → 2026-12-23 158（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c14daf3182a3` · [字段定义](../../DATASET.md)*
