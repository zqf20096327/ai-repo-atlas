# thinksmart-systems/alan

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/thinksmart-systems/alan) · [官网](https://alanworks.app) · 组织维护

**把 agent 当作文件的终端可编程个人计算环境**

基于 Rust 实现的 alan9 平台，将 agent 表示为普通 Process：以 /proc、/srv、命名空间与挂载组织系统，Agent Execution Engine 运行 AI 图灵机循环，并把 agent 状态经 AgentFS 投影为文件（tape、checkpoint、rollout）。提供终端 Shell、斜杠命令、技能包管理（q 命令）与 Host Mount 显式授权机制。面向希望在终端内以文件接口运行 agent 的开发者。仓库处于早期开发，macOS 桌面版已退役，仅保留标准终端形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 以普通 Process 形式存在，状态投影为 AgentFS 文件（tape/checkpoint/rollout）
- 任一 POSIX/VT 终端均可运行（iTerm2/Kitty/tmux/SSH 等）
- q 命令在 alan9 命名空间内安装/升级技能包，不接受原始 Host 路径
- 提供 governed/confined/trusted 信任档位与显式 Host Mount 授权

## 适用场景

- 在终端里以管道方式把任务交给 agent 并取回 stdout 结果
- 以文件接口（/proc、/agent/<pid>）检查和恢复 agent 执行状态
- 在授权挂载的项目目录内让 agent 操作文件

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Everything is a file. Even an agent.
> L22: Alan is a programmable personal computing environment. The repository is in
> L27: - an Agent Execution Engine that runs the AI Turing-machine loop and projects

## 星数曲线

```mermaid
xychart-beta
    title "thinksmart-systems/alan 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 14, 15, 15]
```

2026-11-30 10 → 2026-12-29 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8d70cb365e8e` · [字段定义](../../DATASET.md)*
