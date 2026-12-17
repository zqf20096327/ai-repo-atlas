# erkamyaman/sleepytoken

⭐ 1,882 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度编码代理，用掉未用完的订阅额度，把笔记里的想法做成项目**

一个 CLI 编排器：读取 Claude Code、Codex、Gemini CLI 等代理的会话日志以估算剩余用量窗口，从笔记、TODO 注释、issue 等 9 类来源挖掘并排序想法，由代理逐项生成 SPEC.md 后并行构建项目。某代理达到用量上限时任务交回队列，窗口重置后继续；每个任务文件夹是独立 git 仓库，按运行写检查点提交。默认阻止 push/发布/花钱等外部动作，笔记中密钥在发送前替换为 [redacted]。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取各代理会话日志中的限额与重置时间，按剩余预算调度任务
- 从代理会话、Markdown/Org 笔记、Apple Reminders、GitHub issues 等 9 类来源挖掘想法并排序
- 任务文件夹为本地 git 仓库，每次运行写检查点提交，中断后可继续
- 安全机制：禁外部动作、笔记注入防护、发送前脱敏

## 适用场景

- 订阅额度在窗口重置前还有剩余时，让它夜里跑想法
- 把 Obsidian/Logseq 里积攒的 TODO 变成原型项目
- 给自己仓库里的 FIXME 在独立分支上过夜修复

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L91: |Agent|Runs as|Knows its budget from|

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 446 --> 2012
    line [576, 761, 969, 1098, 1246, 1665, 1882]
```

2026-12-10 576 → 2026-12-17 1,882（+1,306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f10260694a0a` · [字段定义](../../DATASET.md)*
