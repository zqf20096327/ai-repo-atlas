# erkamyaman/sleepytoken

⭐ 2,519 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间编排已装编码 agent，消费剩余订阅额度完成待办想法**

一个 CLI 工具：读取用户的 agent 会话记录、Markdown/Org 笔记、TODO 注释、GitHub issues 等来源并按重复与近期程度排序想法，由 agent 逐条转化为 SPEC.md，然后在夜间并行驱动 PATH 上已安装的编码 agent（Claude Code、Codex、Gemini CLI 等）执行任务，额度用尽则等待窗口重置并接续，早晨输出报告。任务在本地 git 仓库分支上进行且不推送，发送前对密钥等做脱敏。支持 macOS/Linux/Windows 预编译二进制与 brew/npm/cargo 安装。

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

- 读取会话、笔记、TODO 注释、issues 等 9 类想法来源并排序
- 并行驱动多个已装 agent，读取各 agent 用量窗口并在额度重置后接续任务
- 每个任务为独立本地 git 仓库，按 run 生成 checkpoint commit，修复不自动推送
- 发送给 agent 前对密钥、token、密码、邮箱做 [redacted] 脱敏

## 适用场景

- 夜间消费订阅额度内未用完的 AI 用量
- 把笔记里一直没动手的想法转成项目或研究产出
- 在自己的仓库里夜间生成修复分支，早晨审阅合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24:  Reads your Claude, Codex, Gemini and other agent sessions, your notes, TODO comments and issues, and ranks the ide
> L33:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 382 --> 2713
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519]
```

2026-12-10 576 → 2026-12-23 2,519（+1,943）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6c2c8be3122f` · [字段定义](../../DATASET.md)*
