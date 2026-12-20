# erkamyaman/sleepytoken

⭐ 2,266 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度已装编码 agent 的 CLI：把剩余额度用来实现笔记里的想法**

一个 Rust 编写的 CLI 工具，读取用户的 agent 会话、Markdown/Org 笔记、TODO 注释、GitHub issues 等来源，对想法排序后交由本机已安装的编码 agent（Claude Code、Codex、Gemini CLI 等）在夜间无人值守地完成。它会读取各 agent 的用量窗口与重置时间做任务排程，一个 agent 到限额时任务回队列，窗口重置后继续。输出晨报、事件回放与每任务独立 git 仓库的检查点提交；发送前对密钥等做脱敏。通过 brew/npm/cargo 安装，提供 macOS/Linux/Windows 预编译二进制。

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

- 读取 Claude/Codex/Gemini 等 agent 的会话日志获取用量窗口并据此排程
- 从 agent 会话、笔记、TODO、GitHub issues 等 9 类来源挖掘并排序想法
- 任务文件夹为独立 git 仓库，每次运行一个检查点提交，不自动 push
- 想法外发前将密钥、密码、邮箱替换为 [redacted] 并只发送短片段

## 适用场景

- 睡前让已订阅的编码 agent 用剩余额度完成笔记里搁置的想法
- 把仓库里的 TODO/FIXME 在夜间自动修在自己的分支上
- 早上用 report/replay 查看夜间完成了什么以及每一步过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 407 --> 2435
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266]
```

2026-12-10 576 → 2026-12-20 2,266（+1,690）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b82494b96b4a` · [字段定义](../../DATASET.md)*
