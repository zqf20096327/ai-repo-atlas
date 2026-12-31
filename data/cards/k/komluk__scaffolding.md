# komluk/scaffolding

⭐ 17 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/komluk/scaffolding) · 个人维护

**给 Claude Code 用户的 spec 驱动多 Agent 编排插件**

以纯 markdown 形式分发的 Claude Code 插件：提供 13 个专职 agent（分析师/架构师/开发者/审查者/调试者等）、39 个可复用技能、21 条命令与 20 个守卫 hook，按阶段声明模型层级（opus/sonnet/haiku），并支持 OpenSpec 风格的规格驱动工作流与 agent 间点对点通信。无需后端、数据库或常驻进程，全部编排逻辑运行在 Claude Code 内置环境；可选的跨设备语义记忆后端（mem0+pgvector+Ollama）默认关闭，缺失时优雅降级。安装需 Claude Code CLI、git 与 node>=22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个专职 agent 与 35+ 技能、21 条命令、20 个 hook 的纯 markdown 编排配置
- 分阶段模型层级声明与跨模型审查（reviewer 用更高层级模型）
- 3 层文件式 agent 记忆协议（共享/agent/会话），可选向量语义记忆
- 18 个安全与生命周期 hook，默认不改变既有行为，全部开关 opt-in

## 适用场景

- 在 Claude Code 中以规格驱动方式拆分分析、架构、开发、审查等工程任务
- 通过并行多 agent 分发工作并用守卫 hook 拦截危险命令
- 跨设备持久化并召回 agent 洞察（启用自托管语义记忆后端）

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: `claude-scaffolding` is a portable, markdown-only Claude Code configuration. It
> L22: **Multi-agent orchestration purpose-built for software engineering.**
> L50:  its report. The plugin emits only literal `sonnet`/`opus`/`haiku`; backend

## 星数曲线

```mermaid
xychart-beta
    title "komluk/scaffolding 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e6d88838ae7a` · [字段定义](../../DATASET.md)*
