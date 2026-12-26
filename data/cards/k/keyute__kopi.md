# keyute/kopi

⭐ 13 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/keyute/kopi) · [官网](https://blow.sg/blog/kopi) · 个人维护

**Go 编写的终端编码 agent：单二进制，沙箱内审批执行**

Kopi 是一个基于 PiG 构建的终端编码 agent，以单个二进制文件分发；PiG 负责agent 循环、会话、providers、上下文压缩、MCP 客户端与技能解析，Kopi 自身提供界面、工具、subagents、工作流、权限与 OS 沙箱。默认从 plan 模式启动，沙箱外操作前请求用户批准。提供全屏 TUI 与 print 两种模式，支持通过 `kopi login` 登录多个 provider、配置默认模型。构建需 Go 与 Task，运行时无其他依赖，覆盖 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制文件，运行时无额外依赖
- 默认 plan 模式，沙箱外操作前请求批准
- 内置 OS 沙箱（macOS Seatbelt / Linux bwrap）与权限规则
- 支持 MCP 服务器、skills、subagents 与 workflows

## 适用场景

- 在终端里以对话方式解释或修改代码
- 通过管道把 git diff 交给 agent 做代码审查
- 需要审批控制的自动化编码任务执行

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Kopi is a terminal coding agent in Go, one binary, built on PiG. PiG runs the agent loop, sessions, providers, compa
> L10: It starts in plan mode and asks before acting outside the sandbox.

## 星数曲线

```mermaid
xychart-beta
    title "keyute/kopi 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-26"]
    y-axis "stars" 5 --> 14
    line [6, 8, 9, 10, 11, 12, 13, 13]
```

2026-12-02 6 → 2026-12-26 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `123bcf767cd2` · [字段定义](../../DATASET.md)*
