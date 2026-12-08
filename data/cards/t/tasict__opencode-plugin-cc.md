# tasict/opencode-plugin-cc

⭐ 40 · JavaScript · Apache-2.0 · 推送 2026-08-29 · [GitHub](https://github.com/tasict/opencode-plugin-cc) · 个人维护

**Claude Code 插件：在工作流内调用 OpenCode 委派任务与代码评审**

一个把 OpenCode 接入 Claude Code 工作流的插件：提供斜杠命令从 Claude Code 内发起只读代码评审、对抗式评审，或把编码任务委派给 OpenCode 并管理后台作业（状态/结果/取消）。通过 OpenCode 的 HTTP REST API 与 SSE 流式通信，由 companion 脚本自动启停服务器，含任务卡死自动修复、评审门禁钩子，以及多项超时/认证环境变量配置。安装依赖 curl 安装脚本克隆仓库至 Claude Code 插件目录；要求 Node.js 18.18+ 且 OpenCode 已配置 AI provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个斜杠命令：评审、对抗式评审、任务委派与后台作业管理
- Stop 钩子实现评审门禁：检出问题可阻止 Claude 停止以便先行修复
- companion.mjs 提供卡死作业自动修复（auto-heal）与 doctor --fix 权限修复
- 通过 OpenCode HTTP REST API + SSE 通信，服务器自动启动管理

## 适用场景

- 在 Claude Code 内用第二模型做代码评审
- 把编码任务委派给 OpenCode 后台执行
- 为长任务设置卡死检测与自动修复

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Use OpenCode from inside Claude Code for code reviews or to delegate tasks.
> L11: This plugin is for Claude Code users who want an easy way to start using OpenCode from the workflow
> L41: - Claude Code (CLI, desktop app, or IDE extension)

## 星数曲线

```mermaid
xychart-beta
    title "tasict/opencode-plugin-cc 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-04 40 → 2026-12-08 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `71fbf58ed584` · [字段定义](../../DATASET.md)*
