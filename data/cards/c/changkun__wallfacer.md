# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**本地运行的自主编程工程平台：聊天→规格→任务→Agent 实现**

以 Go 编写的开源工程平台，在本机运行，通过用户已有的模型账号（Claude、OpenAI、Cursor 等）驱动多个 agent 并行工作。工作流为：在聊天中讨论想法、写成 spec、拆分为看板任务；每个任务由独立 agent 在独立分支副本上执行，其他 agent 负责测试与评审，被接受的结果由平台提交合并。每一步均可手动开关以控制自动化程度，支持定时例程与全自动循环，提供浏览器控制台、HTTP API 与 doctor 自检命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天→spec→任务拆分→agent 实现→测试评审→合并的完整流程
- 每个任务独立分支副本，多任务并行且不影响本地文件
- 每步可切换自动化程度，支持定时例程与全自动运行
- 浏览器控制台查看 diff、步骤、成本与耗时，支持行内评论

## 适用场景

- 把一个想法从对话推进到被合并的代码
- 多个编程任务并行交给不同 agent 处理
- 大型工作先写规格再让 agent 拆分排期执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform. Agents write code faster than anyone can read it, so it brings the
> L15: It is open source and runs on your computer, with the accounts you already have: Claude, OpenAI, Cursor or another 

## 星数曲线

```mermaid
xychart-beta
    title "changkun/wallfacer 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-28"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-11-29 115 → 2026-12-28 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `27f9c1dee277` · [字段定义](../../DATASET.md)*
