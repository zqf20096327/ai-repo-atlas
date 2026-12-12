# erkamyaman/sleepytoken

⭐ 761 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度编码代理消费剩余订阅额度，把笔记中的想法变成项目**

一个 CLI 编排器：读取你的 agent 会话（最近 21 天）、Markdown 笔记、TODO 注释和 GitHub issues，对反复出现的想法排序；由代理逐决策推演生成 SPEC.md，随后多个已安装的编码代理并行施工，额度用尽的任务移交下一位，窗口重置后回归。每个任务文件夹是独立 git 仓库，带检查点提交；默认禁止 push/发布/外发。仅使用订阅额度，不使用自有 API key。预编译二进制覆盖三大平台，也可经 brew/npm/cargo 安装。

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

- 从会话、笔记、TODO 注释、issues 等来源挖掘并排序想法
- 多代理并行施工，额度耗尽自动移交并等待窗口重置
- 本地脱敏（密钥/邮箱替换为 [redacted]）后才交给选 idea 的代理
- 任务文件夹为 git 仓库，每 15 分钟检查点，早晨输出 REPORT.md

## 适用场景

- 睡前让闲置的订阅额度把想法清单做成项目分支
- 把散落在 Obsidian/TODO 注释/issue 里的点子集中排序执行
- 修复自有仓库：改动留在本地分支，早晨决定保留或丢弃

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L82: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L95: Where a budget is readable, sleepytoken plans with it: an agent already at its limit waits for its

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 558 --> 779
    line [576, 761]
```

2026-12-10 576 → 2026-12-12 761（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2d2c195849b7` · [字段定义](../../DATASET.md)*
