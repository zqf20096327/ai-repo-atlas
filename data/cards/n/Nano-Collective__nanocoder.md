# Nano-Collective/nanocoder

⭐ 2,591 · TypeScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Nano-Collective/nanocoder) · [官网](https://docs.nanocollective.org/nanocoder) · 组织维护 · 中文 README

**终端开源 coding agent：自带模型、本地优先**

Nanocoder 是运行在终端中的 agentic coding 工具，由社区集体 Nano Collective 维护而非公司。用户自选模型来源：本地模型经 Ollama，或任意 OpenAI 兼容 API（OpenRouter、Requesty、Anthropic、Google）。支持以 CLI 参数指定 provider/model 非交互运行、diff-only 代码 review（需 TTY）、基于 Git 与 gh CLI 的 PR worktree 工作流，以及全屏/内联两种渲染模式。提供 skills、子代理、MCP 服务器、检查点、守护进程等功能，文档含配置与命令参考。无付费层级与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 架构：本地 Ollama 或任意 OpenAI 兼容 API
- PR worktree 命令：基于 Git 与 gh CLI 在独立目录检出 PR
- 全屏（备用屏幕缓冲）与内联两种渲染模式
- Skills（命令/子代理/工具/事件触发器）、生命周期钩子、检查点、MCP 服务器支持

## 适用场景

- 在终端用本地模型跑 agentic coding 而不把代码发送到云端
- 用自选 API provider 按项目指定模型运行代码分析任务
- 在隔离 worktree 中让 agent 处理 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: An open coding agent for your terminal, built by a community collective rather than a company. Bring your own model,
> L8: Built by the Nano Collective, a community collective building AI tooling not for profit, but for the community. Nano
> L26: npm install -g @nanocollective/nanocoder

## 星数曲线

```mermaid
xychart-beta
    title "Nano-Collective/nanocoder 星数(近 22 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02"]
    y-axis "stars" 2528 --> 2596
    line [2541, 2540, 2543, 2544, 2533, 2552, 2560, 2565, 2567, 2569, 2571, 2572, 2574, 2577, 2579, 2582, 2583, 2585, 2587, 2588, 2590, 2591]
```

2026-10-30 2,541 → 2026-12-02 2,591（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `035d2b561f80` · [字段定义](../../DATASET.md)*
