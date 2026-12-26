# erkamyaman/sleepytoken

⭐ 2,743 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度已装编码代理消耗剩余额度，把笔记想法做成项目**

一个 CLI 编排器：读取用户与各编码代理的会话记录、Markdown/Org 笔记、TODO 注释、GitHub issues 等来源，对反复出现的想法排序并挑选当晚任务；逐项生成 SPEC.md 后，让用户已安装的代理（Claude Code、Codex、Gemini CLI、Grok CLI 等）并行执行，额度耗尽则等待窗口重置并由下一代理接手，晨间输出报告。各任务文件夹为独立 git 仓库，逐次 checkpoint，修复停留在本地分支不推送。提供 brew/npm/cargo 安装与预编译二进制。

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

- 读取 21 天内代理会话与多种笔记源，按频次/新近度对想法排序
- 按各代理可读的额度与重置时间规划调度，额度耗尽后窗口重置再续
- 任务文件夹独立 git 仓库，每次运行一个 checkpoint commit
- 本地 Web 页面（仅 127.0.0.1）实时查看当晚运行

## 适用场景

- 睡前把订阅套餐里将过期的额度变成实际产出的任务
- 让代理通宵处理笔记里搁置已久的想法与仓库修复
- 早上查看报告决定保留、继续或丢弃夜间成果

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L33:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L100: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 360 --> 2959
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593, 2669, 2743]
```

2026-12-10 576 → 2026-12-26 2,743（+2,167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `90156d81212b` · [字段定义](../../DATASET.md)*
