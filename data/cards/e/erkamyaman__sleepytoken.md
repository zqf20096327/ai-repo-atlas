# erkamyaman/sleepytoken

⭐ 3,023 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度 CLI：用剩余的 AI 订阅额度把你笔记里的想法建成项目**

sleepytoken 读取本地 agent 会话记录、Markdown/Org 笔记、TODO 注释、GitHub issues 等来源，对想法排序并挑选当晚任务；随后调度用户已安装的编程 agent（Claude Code、Codex、Gemini CLI、Grok CLI 等）并行执行，读取各 agent 的用量窗口与重置时间做预算规划，一个 agent 达到限额时任务移交或等待窗口重置。 idea 在发送给挑选 agent 前对密钥、token 等做脱敏。以原生二进制与 npm/cargo/brew 分发，支持 macOS、Linux、Windows。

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

- 读取会话、笔记、issues 等 8 类来源并按复现频率排序想法
- 按各 agent 用量窗口做预算规划与任务接力（NOTES.md 交接）
- idea 发送前自动脱敏密钥/token/邮箱
- 本地 Web 页面实时查看运行状态，仅监听 127.0.0.1

## 适用场景

- 睡前让已订阅的编程 agent 消化笔记里搁置的想法
- 把 TODO 注释和 GitHub issues 自动变成分支上的修复
- 早上查看 REPORT.md/PDF 了解夜间完成了什么

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L100: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L114: Where a budget is readable, sleepytoken plans with it: an agent already at its limit waits for its

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 332 --> 3267
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593, 2669, 2743, 2799, 2859, 2958, 2981, 3023, 3023]
```

2026-12-10 576 → 2027-01-02 3,023（+2,447）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5021b8fa6e15` · [字段定义](../../DATASET.md)*
