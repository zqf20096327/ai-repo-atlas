# usecastor/castor

⭐ 19 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/usecastor/castor) · [官网](https://usecastor.dev) · 个人维护

**为云端编码 agent 提供本地沙箱执行的 Rust MCP 基础设施**

Castor 是一个 Rust 编写的 MCP 服务器，让云端编码 agent（负责规划与审查）把仓库工作分派到本地沙箱中的 10 工具 coworker 执行，coworker 对接任意 OpenAI 兼容引擎。机制上提供 3 个 stdio MCP 工具（分派切片、管理后台任务、管理引擎生命周期），任务完成后返回含 git diff 与命令清单的确定性回执；写入前经 AST 语法门校验，会话持久化并保持 prefix cache 命中。沙箱按操作系统用 Landlock+seccomp、restricted tokens、Seatbelt 实现隔离。README 附 SWE-rebench 10 任务基准数据，安装走 npm/cargo 或预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个 MCP 工具桥接云端规划与本地执行，后台任务返回确定性回执
- 本地 coworker 提供 10 个工具（读写文件、搜索、bash、Python REPL 等）
- 写文件经 AST 语法门校验并支持回滚；跨切片复用会话保持 prefix cache
- OS 级沙箱：Linux Landlock+seccomp、Windows Job Objects、macOS Seatbelt

## 适用场景

- 让云端编码 agent 把代码修改与测试在本仓库本地执行
- 受限网络或离线环境下用本地引擎跑 agent 编码任务
- 通过 trace viewer 与 stats 观测 agent 任务的执行过程与开销

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L13: **Local execution for cloud coding agents.** Cloud models plan and review; Castor runs repo work locally through a 
> L68: Castor exposes exactly three tools over stdio:
> L97: Writes from `write_file` and `edit_file` pass an AST syntax gate before they reach disk. Sessions are persistent an

## 星数曲线

```mermaid
xychart-beta
    title "usecastor/castor 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-07", "2026-12-21", "2026-12-25", "2026-12-28"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 19, 19]
```

2026-11-29 14 → 2026-12-28 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9208985dafb9` · [字段定义](../../DATASET.md)*
