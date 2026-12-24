# prime-radiant-inc/evener

⭐ 252 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/prime-radiant-inc/evener) · 组织维护

**读取、编辑、运行命令循环执行任务的编码 agent**

Evener 是一个在用户项目中工作的编码 agent：给定目标后循环执行读取文件、编辑代码、运行命令与结果检查。提供三种使用形态：hub 服务（`evener hub`）连接各客户端、CLI 供脚本调用、iPhone 原生客户端远程访问。支持 Git worktree 隔离并行编辑、定时任务（cron）、通过 ACP 接入外部 agent 工具（Claude Code、Codex 等）、沙箱 JavaScript 中的 Code Mode、MCP 服务器与 skills/plugins/hooks 扩展。文档提醒停止会话不会撤销已做的编辑，使用陌生仓库前应审查沙箱设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 循环式编码 agent：读取、编辑、运行命令并检查结果
- hub 服务统一连接本地/远程客户端、外部 ACP 工具与定时任务
- Git worktree 隔离并行编辑，支持 cron 定时会话
- 可扩展 skills、plugins、hooks 与 MCP 服务器（含 OAuth）

## 适用场景

- 给一句 prompt 让 agent 自主完成代码修复并自验结果
- 在 CLI 脚本与自动化流程中批量运行编码任务
- 通过浏览器或 iPhone 远程跟进和调整 agent 的工作
- 并行开发时用 worktree 隔离多个 agent 的修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Evener is a coding agent that works in your project: it reads files, runs commands, edits code, and checks the resul
> L38: Evener can send project content to your selected model provider and execute tools on the session's host. Review san

## 星数曲线

```mermaid
xychart-beta
    title "prime-radiant-inc/evener 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 203 --> 255
    line [207, 209, 211, 215, 217, 221, 224, 232, 234, 235, 239, 242, 246, 248, 249, 251, 251]
```

2026-11-25 207 → 2026-12-24 251（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9ca3febf9a09` · [字段定义](../../DATASET.md)*
