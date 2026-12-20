# mcpspan/mcpspan

⭐ 25 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mcpspan/mcpspan) · [官网](https://mcpspan.com) · 组织维护

**MCP 服务器自托管分析平台：查看调用、延迟与失败原因**

面向 MCP 服务器作者的自托管可观测性平台：在服务器中接入一行代码或使用代理，即可按客户端统计工具调用、资源读取与 prompt 获取，输出中位数/P95 延迟、响应大小、token 成本、失败分类、会话逐步记录与版本发布对比。数据不出本机，参数值不离开服务器进程。仪表盘通过 docker compose 运行，提供 Slack/Discord 告警、CSV/NDJSON 导出与 OpenTelemetry 转发；其 API 本身也是 MCP 服务器，可被 agent 查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行代码接入或代理方式，无需改动工具注册逻辑
- 失败分类：handler 异常、工具返回错误、参数被拒、不存在的工具及 agent 后续行为
- 版本发布报告：逐工具对比错误率、延迟变化与描述/schema 变更影响
- 8 种语言 SDK（TypeScript/Python/Go/C#/Java/Rust/Ruby/PHP）与 npx lint 工具

## 适用场景

- 分析 MCP 服务器上哪些工具被调用、失败率与延迟分布
- 发版后对比新旧版本的工具错误与响应时间变化
- 排查 agent 在哪些工具上卡住或循环重复调用
- 私有环境下自托管监控，数据不出本机

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Open-source, self-hosted analytics for MCP servers.
> L75: 1.4.1 compare with 1.4.0?* The API is an MCP server itself: add

## 星数曲线

```mermaid
xychart-beta
    title "mcpspan/mcpspan 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-30", "2026-12-20"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-21 23 → 2026-12-20 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `64dfc632bf36` · [字段定义](../../DATASET.md)*
