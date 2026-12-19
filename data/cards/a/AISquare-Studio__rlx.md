# AISquare-Studio/rlx

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AISquare-Studio/rlx) · [官网](https://aisquare.studio/rlx) · 组织维护

**给开发者的 AI 编码 Agent 管理器：指挥 Claude Code 与 Codex 协作达成目标**

rlx 以终端界面统一管理多个项目下的 Claude Code 与 Codex 编码代理：用自然语言下达目标后，管理器规划任务并启动 coder、tester、reviewer 代理，但自身不写代码不推送，PR 需人工在 GitHub 批准且 CI 全绿后才合并。支持每个代理多账号登录并在配额用尽时自动切换账号续跑；跨会话记忆基于本地 SQLite 存储（~/.rlx），无云服务依赖；全部功能同时提供 CLI 命令。需 macOS/Linux/WSL2，依赖 tmux 与目标代理本体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号配额管理：代理触顶自动迁移账号并恢复会话
- 跨会话记忆：偏好与项目约定写入每次新会话（Claude Code hooks 接线）
- 管理器唤醒调度：紧急/例行事件分级策略可配置
- 每个功能同时也是 CLI 命令，均支持 --json

## 适用场景

- 同时管理多个项目下的 Claude Code / Codex 代理会话
- 用多个订阅账号绕开单账号用量上限持续跑任务
- 通过 Kimi Code 订阅运行 Claude Code 代理
- 用跨会话记忆让代理每次开局带着项目约定

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: rlx is a manager for your AI coding agents: Claude Code and Codex.
> L19: - **Talk to the manager; it does the rest.** Tell it the goal in plain words.
> L21:  until the goal is met. It never writes code or pushes, and merges a PR only

## 星数曲线

```mermaid
xychart-beta
    title "AISquare-Studio/rlx 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 34
    line [19, 28, 30, 32, 33]
```

2026-12-13 19 → 2026-12-19 33（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b98b6544abc3` · [字段定义](../../DATASET.md)*
