# prime-radiant-inc/evener

⭐ 257 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/prime-radiant-inc/evener) · 组织维护

**给开发者的编码 agent：循环读写代码、执行命令直到完成**

一个运行在用户项目中的编码 agent：读取文件、运行命令、编辑代码并检查结果，通过原生工具调用接入多家模型。使用方式包括浏览器工作区（hub 服务加私有登录链接）、命令行任务，以及 iPhone 应用；支持通过 ACP 连接 Claude Code、Codex 等外部 harness，提供 Git worktrees 隔离并行编辑、定时任务、远程主机操作、MCP 服务器与插件扩展。安装用 shell 脚本，源码构建见开发文档。README 提醒会在所选 provider 上发送项目内容并在主机执行工具。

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

- 读取文件、运行命令、编辑代码的循环式编码 agent，支持原生工具调用
- 浏览器工作区可通过私有登录链接跟随和干预会话
- 经 ACP 运行 Claude Code、Codex 等外部 harness
- Git worktrees 隔离并行编辑、cron 定时会话、远程主机操作

## 适用场景

- 在终端或浏览器里给一个目标，让 agent 读写并验证代码修改
- 用 worktrees 并行跑多个互不干扰的编辑任务
- 通过 cron 定时执行重复性的代码维护会话
- 在 iPhone 上查看和推进项目中的 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Evener is a coding agent that works in your project: it reads files, runs commands, edits code, and checks the resul
> L21: Next, connect a model provider or use an external harness such as Claude Code. The first task walks you through rep

## 星数曲线

```mermaid
xychart-beta
    title "prime-radiant-inc/evener 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 213 --> 261
    line [217, 221, 224, 232, 234, 235, 239, 242, 246, 248, 249, 251, 252, 257, 257]
```

2026-12-02 217 → 2026-12-31 257（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d2bd74dd52ec` · [字段定义](../../DATASET.md)*
