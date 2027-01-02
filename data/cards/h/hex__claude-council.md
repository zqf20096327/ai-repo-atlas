# hex/claude-council

⭐ 1,021 · Shell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hex/claude-council) · 个人维护

**Claude Code 插件：并行询问多个 AI 编码代理并排比较答案**

以 Claude Code 插件和 Claude Desktop 扩展（MCPB）两种形态运行：将同一问题并行发给多个 AI 编码代理（API 形式的 Gemini/OpenAI/xAI/Perplexity/Kimi/OpenRouter，订阅授权的 codex/agy/grok/kimi/cursor-agent CLI，本地 ollama，或 Claude subagents），各座位独立作答后由 Claude 汇总一致点、分歧与建议。支持角色分配、辩论模式、截图输入、后台任务、结果导出；可通过配置或插件内面板存储 API key。Desktop 扩展仅限 macOS/Linux，依赖 bash 脚本，需 curl 与 jq。claude.ai 沙箱环境下不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一问题并行发给多个代理，Claude 生成综合意见
- API key、CLI 订阅授权、本地 ollama 三类座位来源
- 辩论模式、角色分配、自动上下文与后台任务
- tmux 内面板展示各座位状态，支持重试与导出

## 适用场景

- 在架构或框架选型时对比多个模型的意见避免单一模型偏差
- 安全评审或调试陷入僵局时征集多方第二意见
- 让第二个模型在 Claude 停止前审查代码 diff

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code plugin that asks AI coding agents the same question in
> L22: In both, Claude can also call the council as a tool. It asks which seats and
> L58: The `codex`, `agy` (Antigravity), `grok`, `kimi`, and `cursor-agent` CLIs use

## 星数曲线

```mermaid
xychart-beta
    title "hex/claude-council 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 968 --> 1021
    line [972, 975, 978, 982, 983, 984, 985, 988, 994, 996, 999, 1001, 1002, 1004, 1007, 1010, 1012, 1016, 1017, 1017]
```

2026-12-04 972 → 2027-01-02 1,017（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f8f0b04bd209` · [字段定义](../../DATASET.md)*
