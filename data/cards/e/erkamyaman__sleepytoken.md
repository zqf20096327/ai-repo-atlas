# erkamyaman/sleepytoken

⭐ 2,981 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**让已有编码 agent 在夜间用掉剩余额度，把笔记里的想法变成项目**

一个 CLI 编排器：读取 Claude Code、Codex、Gemini CLI 等 agent 的会话记录与用户的 Markdown/Org 笔记、TODO 注释、GitHub issues 等来源，对想法做排序，由 agent 逐条质询生成 SPEC.md 后并行构建，额度耗尽的 agent 等待窗口重置并从 NOTES.md 接续任务。早晨输出报告，任务文件夹各自为本地 git 仓库且不推送。提供 brew/npm/cargo 安装与 macOS/Linux/Windows 预编译二进制，敏感信息在发送给挑选 agent 前被脱敏。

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

- 读取 14 种以上 agent 的会话与额度信息，按剩余额度排程并在窗口重置后接续任务
- 想法来源覆盖笔记（Obsidian/Logseq/Bear/Apple Notes）、TODO 注释、GitHub issues 与 Notion/Linear/Jira
- 每个想法经 agent 逐问质询生成 SPEC.md，笔记无法支撑的答案标记为猜测
- 任务文件夹为独立本地 git 仓库，逐 run 打 checkpoint commit

## 适用场景

- 睡觉前启动，让订阅额度重置前的剩余用量被用于构建积压想法
- 把笔记和 TODO 里反复出现但未开工的想法整理成项目
- 在本人仓库分支上让 agent 自动完成修复，早上查看报告决定去留

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L104: |Claude Code|`claude -p`, edits accepted, `Bash` allowed with `git push`, `gh`, `npm publish` and `cargo publish` 
> L111: |OpenCode, Qwen Code, Droid, Amp, Goose, Crush, Aider|their headless modes (Qwen `--yolo`, Droid `--auto medium`, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5606594aae03` · [字段定义](../../DATASET.md)*
