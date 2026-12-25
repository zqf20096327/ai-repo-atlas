# HugMoraes/gemini-cli-workflow

⭐ 3 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HugMoraes/gemini-cli-workflow) · 个人维护

**给有 Gemini CLI 的团队：可视化编排多 agent 工作流**

本地运行的零依赖 Web 应用，用积木块构建工作流，每个 agent 块对应一次无头 Gemini CLI 调用，可配置各自的提示词、上下文、工具、MCP 服务器与记忆，无依赖关系的块并行执行。支持定时/cron 调度、终端与 HTTP API 触发、并发运行管理、JSON 实时保存，Gemini CLI 缺失时自动降级为 mock 引擎。无构建步骤，node server.js 即可启动；依赖 Node.js 20+ 与可用的 Gemini CLI 账号（个人账号已停用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 种积木块（agent/Merge/Condition/For each/Shell 等）的可视化工作流编辑器
- 每 agent 块隔离：独立提示词、GEMINI.md 上下文、工具策略与 MCP 服务器
- 定时、cron、终端 CLI 与本地 HTTP API 多种触发方式
- mock 引擎可在无 Gemini CLI 时测试工作流连线

## 适用场景

- 公司有 Gemini 合同，把多个 agent 串成自动化流程
- 多个评审 agent 并行处理同一文档再汇总
- 定时执行带模型调度的自动化任务

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: A local web app for building workflows out of blocks, where each agent block is one
> L15: side is plain HTML and JavaScript. The only external program is Gemini CLI itself.
> L76: - **Block editor** with eight block types: Input, Gemini agent, Merge, Condition,

## 星数曲线

```mermaid
xychart-beta
    title "HugMoraes/gemini-cli-workflow 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c52baafe5d6e` · [字段定义](../../DATASET.md)*
