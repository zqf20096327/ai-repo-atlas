# erkamyaman/sleepytoken

⭐ 2,799 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度已有编码 agent 消耗剩余额度的 CLI**

Rust 编写的 CLI 工具，在用户睡眠时段运行其已安装的编码 agent（Claude Code、Codex、Gemini CLI 等），把订阅窗口内未用完的额度转为实际工作：读取 agent 会话、Markdown/Org 笔记、TODO 注释与 GitHub issues 等想法来源，排序后由 agent 生成 SPEC 并并行构建，额度耗尽的任务在窗口重置后继续。每个任务为独立 git 仓库并逐次 checkpoint，清晨生成 REPORT.md。默认不发送任何内容，敏感信息在交给 picking agent 前替换为占位符。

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

- 读取 7 类想法来源（agent 会话、笔记、issues 等）并按重复度与时间排序
- 并行调度多个 agent，额度用尽自动挂起、窗口重置后接续
- 任务落盘为独立 git 仓库，每次运行一个 checkpoint commit
- 敏感信息（密钥/密码/邮箱）在发送前替换为 [redacted]

## 适用场景

- 睡觉前启动，把订阅剩余额度用来完成笔记里搁置的想法
- 给 agent 指定具体任务（研究、发布素材、仓库修复）跑一整夜
- 清晨查看报告并决定保留、续做或丢弃每个产出分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L100: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L111: |OpenCode, Qwen Code, Droid, Amp, Goose, Crush, Aider|their headless modes (Qwen `--yolo`, Droid `--auto medium`, 

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 354 --> 3021
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593, 2669, 2743, 2799]
```

2026-12-10 576 → 2026-12-27 2,799（+2,223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4eafa43e465` · [字段定义](../../DATASET.md)*
