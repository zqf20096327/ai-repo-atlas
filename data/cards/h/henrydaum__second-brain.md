# henrydaum/second-brain

⭐ 693 · Python · 推送 2026-12-04 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管 AI agent 操作系统：内核+插件架构执行多模态任务**

以小型内核（插件契约、SDK、插件运行沙箱、安全策略、插件加载卸载）加全插件化结构组织的自托管 AI agent，通过本地文件智能、工作流自动化与 LLM 调用完成任务，支持多模态与多消息平台通信；主题标签含 cronjob 调度与数据库。终端 REPL 为默认前端，--no-repl 可无头运行；插件开发有 docs/SDK.md 参考与 templates/ 示例，改动代码前需阅读 AGENTS.md；可变数据存放在用户数据目录或 $SECOND_BRAIN_DATA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核+插件架构：agent loop 本身也是插件，每次调用经安全策略中介
- 提供插件 SDK、示例插件与安全策略文档（SDK.md/POLICY.md）
- 终端 REPL 前端，支持 --no-repl 无头运行
- 支持 cronjob 调度与多消息平台通信（主题标签）

## 适用场景

- 自托管一个可加载插件的个人 AI agent
- 为 agent 编写自定义插件并用 SDK 调试运行
- 用定时任务调度 agent 自动执行工作流

## 场景标签

`RAG` `多模态` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An operating system for AI agents.** The agent loop is a plugin, and every call is mediated.
> L5: A self-hosted AI agent built on a small *kernel* — the plugin contract, the SDK,
> L6: boxes that plugins run in, the security policy and the loading and unloading of plugins —

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 670 --> 695
    line [677, 672, 682, 686, 685, 683, 685, 686, 687, 686, 687, 688, 689, 690, 691, 692, 693, 692, 691, 693, 693]
```

2026-11-02 677 → 2026-12-05 693（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c73efe918bee` · [字段定义](../../DATASET.md)*
