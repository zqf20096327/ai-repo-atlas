# erkamyaman/sleepytoken

⭐ 1,098 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度工具：用剩余订阅额度让编码 agent 通宵完成笔记里的想法**

读取用户的 agent 会话、Markdown/Org 笔记、TODO 注释、GitHub issues 等来源，对反复出现的想法排序，由 agent 自问自答生成 SPEC.md，再以无头模式并行调度本机已安装的多个编码 agent（Claude Code、Codex、Gemini CLI 等）通宵执行任务。依据各 agent 会话日志中的用量与重置时间安排预算，任务文件夹为独立 git 仓库并做检查点提交，早晨输出报告。声明不使用 API key，仅依赖已有订阅登录；不推送、不发布、不发送任何内容。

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

- 读取 agent 会话、笔记、TODO 注释、issues 等 9 类来源并排序想法
- 按各 agent 会话日志中的用量与重置时间分配预算并接力任务
- 每个任务文件夹为 git 仓库，逐步检查点提交，可用 replay 回放整夜过程
- 文本脱敏后才交给 agent，禁用 push/PR/发布/付费等外部动作

## 适用场景

- 睡觉前把没空做的想法排队，让订阅额度在重置前被用掉
- 整夜并行跑多个编码 agent 做调研、写文档或修自己仓库的分支
- 早晨查看报告了解哪些任务完成了、代码在哪个分支

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L89: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L100: |OpenCode, Qwen Code, Droid, Amp, Goose, Crush, Aider|their headless modes|their limit messages|

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 524 --> 1150
    line [576, 761, 969, 1098]
```

2026-12-10 576 → 2026-12-14 1,098（+522）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `18d2c934777e` · [字段定义](../../DATASET.md)*
