# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护

**为开发者提供 Rust 编写的通用 Agent 运行时与 Harness 平台**

用 Rust 实现的 agent 引擎：统一以 `run_command` 一个工具驱动模型，由引擎管理上下文、审批、中断恢复与结果校验。在同一引擎上提供两个 agent：Studio（修 bug、跑测试、写发布说明）与个人 agent（记忆偏好、跟踪承诺）。支持 MCP 接入既有工具、语义记忆与定时任务等 host-control 工具、浏览器与桌面操作工具，并提供 95 个公开 benchmark 用例。构建需要 Rust 1.100+ 与 Cargo；可配置本地或远程模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 `run_command` 工具加权限检查的执行模型，含沙箱与白名单命令
- 支持审批恢复、中断重启后任务恢复与结果校验
- MCP 协议接入既有工具，提供语义记忆与定时任务等 host-control 工具
- 内置浏览器与桌面窗口操作工具，附 95 个公开评测用例

## 适用场景

- 让 agent 在仓库中修 bug、跑测试并生成发布说明
- 构建需要审批、恢复与结果校验的 agent 应用
- 用公开 benchmark 用例评测 agent 行为

## 场景标签

`Agent 框架` `AI 助手` `模型评测` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: # Jeeves · An open-source agent engine for frontier LLMs
> L11: **One model tool, `run_command`, serves both agents.** Start with Bash and add research, browser control or long-te
> L55: All you need is Rust 1.100+ and Cargo. Run this example from the repository root. It uses a local scripted model an

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-17"]
    y-axis "stars" 45 --> 119
    line [112, 94, 51, 53, 59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-19 112 → 2026-12-17 112（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8adf83aacc8f` · [字段定义](../../DATASET.md)*
