# rapttor/sparkbots

⭐ 13 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/rapttor/sparkbots) · [官网](https://rapttor.github.io/sparkbots/) · 个人维护

**在 3D 虚拟办公室中可视化并管理多个 AI coding agent 会话**

读取 Claude Code、Codex、OpenCode 的会话历史，将其渲染为一个低多边形 3D 校园：每个会话是一个桌前的机器人，每个项目是一个区域，用状态颜色区分工作/等待/出错/空闲。提供侧边栏聊天面板（流式回复、fork、队列消息）、按日/项目/模型/服务的用量统计（本地 SQLite 存储）、以及默认关闭的公共 3D 大厅 Unity。本地运行，数据不出机器；含装饰性小游戏、饮水机闲聊等纯娱乐内容（无模型调用）。需 Node 22.13+ 与 pnpm，脚本一键安装。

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

- 将 agent 会话映射为 3D 机器人，状态一眼可辨（工作/等待/出错/完成）
- 侧边栏与会话聊天、fork、kanban 卡片派发，内置安全护栏（不写终端打开的会话、不使用 --dangerously-skip-permissions）
- 按日/项目/模型/服务的用量统计与估算成本，存于本地 SQLite
- 可选的公共 3D 大厅 Unity，默认关闭

## 适用场景

- 同时跑多个 agent、想知道谁在等权限确认
- 查看各项目本周 token 用量与成本估算
- 在 3D 界面里直接和某个 agent 会话对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: SparkBots turns the session history of your coding agents into a small low-poly campus you can walk around. Every **
> L37: If you run several agents across several projects, the terminal gives you tabs and scrollback, not awareness. Which
> L50: - Safety rails built in: a session open in a terminal is never written to (fork instead), one run per session at a 

## 星数曲线

```mermaid
xychart-beta
    title "rapttor/sparkbots 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-26", "2027-01-01"]
    y-axis "stars" 8 --> 14
    line [9, 10, 11, 12, 13, 13]
```

2026-12-03 9 → 2027-01-01 13（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0e47dc4b5ddd` · [字段定义](../../DATASET.md)*
