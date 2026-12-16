# erkamyaman/sleepytoken

⭐ 1,665 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间编排已有编码代理消耗闲置订阅额度，自动完成你的点子**

一个 CLI 工具，读取你的代理会话、笔记（Obsidian/Logseq/Org/Bear 等）、TODO 注释、GitHub issues 等来源，对想法排序并生成 SPEC.md，然后并行调度你已安装在 PATH 上的多个编码代理（Claude Code、Codex、Gemini CLI、Grok CLI、Cursor 等）通宵执行任务；额度用尽自动等待窗口重置并交接任务。不使用 API key，只依赖已有订阅登录。每个任务文件夹为本地 git 仓库并做检查点提交，产物不推送。限制：需机器整夜保持唤醒，可执行任务须在数小时内可独立完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从代理会话、多种笔记与 issue 来源挖掘并排序想法
- 多代理并行调度，额度耗尽自动等待重置并从 NOTES.md 接续
- 敏感信息在送出前替换为 [redacted]，仅发送短摘录
- 任务文件夹独立 git 仓库，每 15 分钟检查点提交

## 适用场景

- 睡前把订阅剩余额度转成仓库修复或研究任务
- 把笔记里积压的点子自动变成 SPEC 并实现
- 生成帖子、文档或演示视频等非代码产物

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L180: - **Subscriptions only.** sleepytoken never uses an API key of its own; it runs the agents with the

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 468 --> 1773
    line [576, 761, 969, 1098, 1246, 1665]
```

2026-12-10 576 → 2026-12-16 1,665（+1,089）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `074a020d16c4` · [字段定义](../../DATASET.md)*
