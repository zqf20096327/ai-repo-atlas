# ljedrz/nachalnik

⭐ 14 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ljedrz/nachalnik) · 个人维护

**Rust 编写的透明 agent 运行时与终端 agent 工具**

工作区含两个核心部分：`nachalnik` 是一个 Rust 运行时，把 agent 的上下文、工具、权限与请求作为可读取、可修改的显式状态管理，以状态机循环和 append-only 事件日志实现；`kamchatka` 是构建其上的终端 agent（TUI），逐项展示上下文条目及其成本，允许用户编辑、固定、回滚上下文，shell 命令经 sandlock/Landlock/seccomp 沙箱隔离并在执行前请求许可。另提供 MCP 桥接、模型自省基准 crate，以及支持 OpenAI 兼容/Google/Anthropic 三类 API 方言的 provider crate。仅 Linux 支持沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文、工具、权限与请求均为显式可编辑状态，发送前可打印完整请求
- shell 命令由内核级 sandlock/Landlock/seccomp 沙箱约束，联网需用户应答
- nachalnik-mcp 桥接 MCP 服务器，外部工具以统一 Tool 接口接入
- nachalnik-eval 提供模型自省声明的可证伪基准

## 适用场景

- 在终端里以可控权限运行编码 agent
- 查看并修改发送给模型的上下文内容
- 通过 MCP 接入第三方工具
- 对模型的上下文自省能力做基准测试

## 场景标签

 · 领域:AI 基础设施/agent 框架

## 证据(README 行号)

> L13: To run an agent, use `kamchatka`. To build one, use the runtime
> L107: |**`nachalnik`**|the runtime: a loop that is a state machine, a context that is a list of identified values, and a

## 星数曲线

```mermaid
xychart-beta
    title "ljedrz/nachalnik 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8fbf83ebb76f` · [字段定义](../../DATASET.md)*
