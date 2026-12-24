# kitsch258/loop-guard-agy

⭐ 4 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kitsch258/loop-guard-agy) · [官网](https://github.com/kitsch258/loop-guard-agy) · 个人维护 · 中文 README

**Google Antigravity 生命周期钩子插件，检测并停止模型/工具循环**

面向 Google Antigravity（Desktop、CLI、Web remote-control 及 IDE 扩展）的 lifecycle hook 插件，按会话检测并终止重复执行循环。用 Python ≥3.8 标准库实现，无第三方依赖；通过 PreToolUse/PostToolUse/PreInvocation/PostInvocation 四类钩子事件增量读取 transcript.jsonl，用 SQLite 存储会话状态。内置 6 条规则（逐字重复、无理由续写、只读文件重读、相同工具停滞、工具循环、异步唤醒循环），高危循环默认硬停止，其余默认观察模式；含分层执法、显式等待豁免、进度报告豁免等防误报机制，支持 Bark/Webhook 告警与环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类循环检测规则，高危默认硬停止、其余默认观察模式
- 纯 Python ≥3.8 标准库实现，无第三方包依赖
- 增量 transcript.jsonl 字节偏移摄取，SQLite 会话状态存储
- Bark/Webhook 通知按会话冷却限流，凭据掩码与会话匿名化

## 适用场景

- 阻止 Antigravity agent 反复输出相同回复或无理由续写
- 观察并告警停滞的 shell 命令、状态轮询与定时唤醒循环
- 防止对同一文件切片的重复读取浪费会话步数

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: A lifecycle hook plugin for Google Antigravity (Desktop, CLI, Web `remote-control`, and IDE extensions) that detects
> L7: Implemented with the Python `>= 3.8` standard library (`sqlite3`, `json`, `difflib`, `hashlib`, `urllib` — no third-

## 星数曲线

```mermaid
xychart-beta
    title "kitsch258/loop-guard-agy 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-29 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `325fd32d89dd` · [字段定义](../../DATASET.md)*
