# igitcode20/Claude-Threads

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/igitcode20/Claude-Threads) · 个人维护

**让团队在 Slack/Mattermost 共同驱动 Claude Code 会话的机器人**

把 Claude Code 会话接入 Slack 与 Mattermost 的机器人：在频道中 @提及机器人即可在本地工作目录启动会话，输出、diff、任务列表与权限提示流式呈现到线程；会话运行在用户自己的机器上，依赖已有 Claude Pro/Max 订阅或 API key，支持多工作区并发会话、emoji 权限审批、多人协作邀请、git worktree 隔离、频道记忆、定时任务与消息触发器。通过 npm/bun 全局安装，需要 Node 22+ 或 Bun 与 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话流式呈现到聊天线程，线程回复与 emoji 反应即可控制
- 权限三级模式：default 每次审批 / auto 分类器放行 / bypass 跳过
- 多人协作：!invite 共同参与，提交带 Co-Authored-By 署名
- 频道记忆、自然语言定时任务 !routine 与事件触发 !watch

## 适用场景

- 团队在 Slack 里共同观看并参与 AI 结对编程会话
- 代码不能离开本机/自托管 Mattermost 场景下使用编码 agent
- 为团队频道配置定时任务与事件触发的自动化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: 2. It spawns a real Claude Code session in a working directory on your machine.
> L19: - **Slack and Mattermost** - Connect multiple workspaces at once. Mattermost support means this also works where ch
> L59: npm install -g claude-threads   # with npm

## 星数曲线

```mermaid
xychart-beta
    title "igitcode20/Claude-Threads 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6 --> 51
    line [11, 9, 41, 48, 48]
```

2026-12-17 11 → 2026-12-24 48（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b76b09d29607` · [字段定义](../../DATASET.md)*
