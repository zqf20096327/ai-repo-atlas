# tya5/shellboy

⭐ 3 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tya5/shellboy) · [官网](https://github.com/tya5/shellboy/blob/main/docs/guides/user-guide.md) · 个人维护

**本地优先的终端 Agent：长时运行、可恢复、多线程协作**

以单个二进制 + SQLite 运行的终端 Agent 工具：给模型真实 shell，在本地保存对话、请求/回复的待办关系、命令执行记录与失败状态，重启后可搜索历史并继续未完成的工作。支持后台运行 shell、定时命令、子 Thread 委派任务，提供 TUI 与 CLI，另有可选的浏览器端 Studio。无命令沙箱或逐命令审批，模型命令以用户 OS 权限执行，pre-1.0 阶段升级需备份数据目录。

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

- Ask/reply 机制记录谁欠回复，未答请求跨重启可见可跟进
- Thread 可带历史与工作目录重开，失败与历史本地留痕
- 单二进制、本地 SQLite 存储，支持 Responses/Chat Completions/Anthropic Messages 三种 API 方言
- 提供 TUI/CLI，可选浏览器 UI（Shellboy Studio）

## 适用场景

- 让模型跑长时测试并在中断后恢复上下文继续工作
- 把调查子任务委派给子 Thread 并跟踪其回复义务
- 需要对话、执行记录与失败状态全部本地保存的场景

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first terminal agent for long-running, resumable, multi-agent work.**
> L20: - **One executable:** Use the TUI and CLI with local SQLite storage. Shellboy Studio is an optional browser UI that

## 星数曲线

```mermaid
xychart-beta
    title "tya5/shellboy 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `471abbfef4ef` · [字段定义](../../DATASET.md)*
