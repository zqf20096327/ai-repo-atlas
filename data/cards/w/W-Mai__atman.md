# W-Mai/atman

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/W-Mai/atman) · [官网](https://atman.run) · 个人维护

**给开发者的流驱动 AI 编码 agent 运行时与 .at DSL**

atman 将编码 agent 工作流写成 .at DSL 流程，由运行时编排 LLM 调用、工具、审批与子 agent，每次运行输出可回放、审计的类型化事件轨迹。提供 TUI 终端界面（浮动窗口、Quick Ask、推理强度选择）、守护进程模式与本地 Web 工作台（项目/会话管理、审批、日志、回退分支）。安装方式含 shell 安装脚本、Homebrew 与 Cargo，MIT/Apache-2.0 双许可，要求 Rust 1.85+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .at DSL 编排 LLM 调用、工具、审批与子 agent，LLM 仅是其中一个节点
- 每次运行生成类型化事件轨迹，可回放、审计与监控
- TUI 支持多浮动窗口、Quick Ask 与会话级模型/推理/权限设置
- 守护进程与本地 Web 工作台支持会话迁移、审批与执行恢复

## 适用场景

- 用确定性流程替代单一聊天式编码 agent
- 需要可回放、可审计轨迹的 agent 工作流开发
- 在终端与 Web 工作台间管理多个编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: `atman` turns coding-agent workflows into reproducible flows written in the `.at` language — atman's own DSL for wi
> L49: `examples/agent.at` is a standalone example of the managed agent loop. It demonstrates `llm.call`, session context,

## 星数曲线

```mermaid
xychart-beta
    title "W-Mai/atman 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-04 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1a9e1b43b6fa` · [字段定义](../../DATASET.md)*
