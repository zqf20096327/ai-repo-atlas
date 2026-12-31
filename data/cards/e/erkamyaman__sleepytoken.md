# erkamyaman/sleepytoken

⭐ 2,981 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度本地编码代理，用剩余额度把笔记里的想法做成项目**

一个 CLI 工具（Rust 编写，提供 macOS/Linux/Windows 原生二进制）：夜间按设定时长读取你的代理会话、Markdown/Org/Bear/Apple Notes 笔记、TODO 注释和 GitHub issues，对想法排序后由代理自行提问生成 SPEC.md，再并行调度已安装在 PATH 的多个编码代理（Claude Code、Codex、Gemini CLI 等）逐个执行任务；某个代理额度用尽时任务回队列、窗口重置后继续，早晨输出报告。任务文件夹为独立本地 git 仓库，结果不自动推送；提交给挑选代理前对密钥等做脱敏。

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

- 读取 21 天内的代理会话与多种笔记来源并对想法排序
- 并行调度多个编码代理，额度耗尽自动等待窗口重置并交接任务
- 各代理读取自身用量窗口做预算规划（reserve_percent/weekly_reserve_percent）
- 本地 Web 页面（127.0.0.1:7317）实时查看运行，睡前脱敏密钥/邮箱

## 适用场景

- 睡觉时用订阅未用完的额度让代理做研究、写文档、修仓库问题
- 把散落在 Obsidian/TODO/GitHub issues 里的想法自动变成 SPEC 并实现
- 早上通过 report/replay 查看整夜完成与中断情况

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L100: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 336 --> 3221
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593, 2669, 2743, 2799, 2859, 2958, 2981]
```

2026-12-10 576 → 2026-12-31 2,981（+2,405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b61db724a673` · [字段定义](../../DATASET.md)*
