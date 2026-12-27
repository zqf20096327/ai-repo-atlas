# aannoo/hcom

⭐ 743 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aannoo/hcom) · [官网](https://pypi.org/project/hcom/) · 个人维护

**给多终端 AI 编码代理提供互相通信、监视与派生的协调工具**

hcom 通过 hooks 将各 AI CLI 代理的活动记录到本地 SQLite 数据库，并从中投递消息，使独立运行的编码代理可跨终端、跨机器实时互发消息、观察彼此状态与转录、订阅事件并自动反应，以及派生、恢复、终止代理。支持 15 种 AI CLI 工具的自动接入，其余工具可经 `hcom start` 手动加入；跨设备经 MQTT relay 连接。提供 TUI 仪表盘、工作流脚本（debate/confess 等）与配置系统。安装方式为 uv tool、brew 或安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理间实时消息传递，消息可在工具调用间送达或唤醒空闲代理
- 观察代理状态、转录、文件编辑、终端画面与 token 用量，支持搜索历史会话
- 派生、恢复、终止任意终端或后台无头代理
- 经 MQTT relay 跨设备连接代理

## 适用场景

- 协调多代理流水线，让不同 AI CLI 互为子代理
- 让代理在空闲时自动接收下一个任务
- 多台机器上的代理通过 relay 协同工作

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Connect independent coding agents across terminals and machines. They can message each other, monitor activity, reac
> L83: Hooks record activity to a local SQLite database and deliver messages from it.
> L144: |Tool|Message delivery|Connect|

## 星数曲线

```mermaid
xychart-beta
    title "aannoo/hcom 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 672 --> 749
    line [678, 679, 682, 686, 687, 689, 690, 692, 693, 694, 701, 703, 706, 708, 712, 715, 725, 726, 730, 731, 735, 736, 739, 743]
```

2026-11-28 678 → 2026-12-27 743（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edb7324a03f7` · [字段定义](../../DATASET.md)*
