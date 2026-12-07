# badhope/spark

⭐ 39 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/badhope/spark) · [官网](https://badhope.github.io/spark/) · 个人维护 · 中文 README

**自托管的本地编程 agent：对话驱动读写代码，可审批回滚**

以对话为首界面的本地 agent MVP：读写工作区代码、执行 shell（真实 PTY）、通过 Playwright 操作浏览器页面、连接并管理 MCP 服务器，工具调用默认全局自动批准，但 deny 规则、保护路径与沙箱仍然生效；每轮对话可整体回滚并恢复文件。手机（390×844）与桌面共享同一 agent loop。Python 3.12 + uv 运行，Web UI 跑在 127.0.0.1；支持 OpenAI 兼容端点配置单模型，并内置从不伪装真实模型的 Mock 演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 全局自动批准默认开启，deny 规则、保护路径与沙箱仍拦截危险操作
- 每轮 checkpoint 回滚：文件与对话状态一起恢复
- 内置真实 PTY 终端与 Playwright 实时浏览器视口，agent 与面板共用同一页面
- MCP 服务器管理页含 MCP Registry 浏览与一键预填

## 适用场景

- 在自选工作区里让 agent 读写代码、跑命令并检查 diff
- 手机或桌面远程继续同一 agent 会话
- 接入多个 MCP 服务器并按 glob 配置工具白名单

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Spark — a local agent you can stop, roll back and let run
> L11: Spark 1.4 is a deliberately small, complete local agent MVP: talk to it, let it read and write code, let tool calls
> L137: Writes are sandboxed, protected paths stay protected, a failed turn can be rolled back, and auto-approve still res

## 星数曲线

```mermaid
xychart-beta
    title "badhope/spark 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-07"]
    y-axis "stars" 20 --> 40
    line [21, 25, 29, 31, 30, 38, 39, 39]
```

2026-11-07 21 → 2026-12-07 39（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3a2626b2ad74` · [字段定义](../../DATASET.md)*
