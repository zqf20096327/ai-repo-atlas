# erkamyaman/sleepytoken

⭐ 969 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度已装编码 agent，把闲置订阅额度变成完成任务**

一个 Rust 编写的 CLI 工具，在用户睡觉期间调度机器上已安装的编码 agent（Claude Code、Codex、Gemini CLI 等），利用订阅窗口重置前的剩余额度自动完成工作。它读取 agent 会话、Markdown/Org 笔记、代码 TODO 注释和 GitHub issues 挖掘想法并排序，由 agent 自问自答生成 SPEC.md 后并行构建；agent 达限额即停并将任务交回队列，窗口重置后继续。任务目录为本地 git 仓库，逐次提交检查点，早晨生成报告。默认不推送、不发布、不发消息，只用已有订阅登录，不使用 API key。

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

- 从 agent 会话、笔记、TODO 注释、GitHub issues 挖掘并排序想法
- 多 agent 并行，限额后交接 NOTES.md，窗口重置自动回归
- 每个任务文件夹为独立 git 仓库，逐次检查点提交
- 密钥脱敏替换为 [redacted] 后才发送片段

## 适用场景

- 睡前列好想法，早上收到完成的任务与报告
- 利用 Claude/Codex 等订阅重置前的剩余额度
- 让多个编码 agent 并行处理仓库中的 TODO 修复

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L31:  Every agent works in parallel. When one hits its limit, the next takes the task over from <code>NOTES.md</code>. W
> L85: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 537 --> 1008
    line [576, 761, 969]
```

2026-12-10 576 → 2026-12-13 969（+393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b4a49fb7dea3` · [字段定义](../../DATASET.md)*
