# erkamyaman/sleepytoken

⭐ 2,204 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度闲置 AI 订阅额度，把笔记里的想法自动变成项目**

一个本地运行的 CLI 编排器：读取用户的 agent 会话、Markdown/Org/Apple Notes 笔记、TODO 注释和 GitHub issues，挖掘并排序未完成的想法，夜间在额度重置前并行调度用户已安装的编码 agent（Claude Code、Codex、Gemini CLI 等）来执行任务。支持读取各 agent 的用量窗口做预算规划，限额后任务回队并在窗口重置时继续。每个任务文件夹是独立 git 仓库并按运行做 checkpoint 提交，早晨输出报告。思路提取前在本地做密钥脱敏，仅发送短片段。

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

- 读取 agent 会话、笔记与 issues 做想法挖掘与排序
- 并行调度多个已安装编码 agent，限额后自动换手并在窗口重置时回归
- 任务文件夹独立 git 仓库，每次运行 checkpoint 提交，输出早晨报告
- 想法上传前本地脱敏密钥/密码/邮箱

## 适用场景

- 把订阅额度重置前的剩余用量用于自动完成搁置的项目想法
- 夜间自动整理笔记与 TODO 中的待办并产出代码或文档
- 在多个编码 agent 之间按剩余额度调度并行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L33:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 414 --> 2366
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204]
```

2026-12-10 576 → 2026-12-19 2,204（+1,628）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1d7593c5d150` · [字段定义](../../DATASET.md)*
