# oscarbol09/jvm-mcp

⭐ 10 · Java · MIT · 推送 2026-12-09 · [GitHub](https://github.com/oscarbol09/jvm-mcp) · [官网](https://oscarbol09.github.io/jvm-mcp/) · 个人维护

**给 Claude/Cursor 等 AI 助手提供 JVM 运行时诊断数据的 MCP 服务器**

基于 Java 21 与 JDK Attach API 的 MCP 服务器，通过 JSON-RPC 2.0 stdio 向 Claude Desktop、Cursor、Windsurf 等 MCP 客户端暴露 15 个诊断工具，覆盖内存、堆直方图、线程/死锁、Spring beans、连接池等运行时数据，无需修改目标应用代码。支持单目标模式（--attach/--actuator）与 Actuator 远程模式；附带独立 CLI。发行形式含一键安装脚本、brew/scoop、预编译包、Docker 镜像与源码构建。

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

- 通过 Attach API 附加本地 JVM 进程，目标应用零修改
- 向 AI 助手暴露 15 个 MCP 诊断工具（内存/线程/死锁/beans 等）
- 提供 jvm-mcp doctor 环境诊断与独立 CLI 用法
- 多平台发行：一键脚本、Homebrew、Scoop、Docker、预编译包

## 适用场景

- 让 AI 编程助手读取本地 Spring Boot 服务的实时运行状态
- 排查内存泄漏、死锁、连接池饱和等运行时问题
- 在无法本地附加的环境用 Actuator 远程模式获取指标

## 场景标签

 · 领域:开发者工具/JVM 运行时诊断

## 证据(README 行号)

> L24: **JVM-MCP** attaches locally to target JVM processes using the standard JDK Attach API (`com.sun.tools.attach`), dy
> L247: The server exposes 15 diagnostic tools to AI assistants:
> L3: > **Self-contained Java 21 Model Context Protocol (MCP) server with zero runtime framework overhead.**

## 星数曲线

```mermaid
xychart-beta
    title "oscarbol09/jvm-mcp 星数(近 7 点)"
    x-axis ["2026-10-21", "2026-10-22", "2026-10-24", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 12
    line [3, 5, 6, 10, 11, 10, 10]
```

2026-10-21 3 → 2026-12-11 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e14cda9c9e90` · [字段定义](../../DATASET.md)*
