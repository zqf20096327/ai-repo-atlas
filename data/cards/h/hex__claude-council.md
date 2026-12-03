# hex/claude-council

⭐ 972 · Shell · MIT · 推送 2026-11-30 · [GitHub](https://github.com/hex/claude-council) · 个人维护

**Claude Code 插件：并行向多个 AI 编码代理提问并排对比答案**

作为 Claude Code 插件运行，将同一问题并行发送给多个 AI 编码代理/模型（即"席位"），各席位独立作答后由 Claude 汇总一致性、分歧与建议的综述。运行环境分三类：Claude Code 终端、Claude Desktop Code 标签页、以及普通聊天用的 Desktop 扩展（MCP 工具 + 答案面板，仅 macOS/Linux，因依赖 bash 脚本）。接入方式包括 API key（OpenAI/Gemini/xAI/Perplexity/Kimi/OpenRouter）、订阅授权的 CLI（codex/agy/grok/kimi/cursor-agent 等）与本地 ollama。安装依赖 curl 与 jq；支持辩论、角色分工、自动上下文、图像输入、后台任务、导出等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行询问多个 AI 代理并展示各自答案，Claude 生成分歧综述
- 三种接入：API key、订阅授权 CLI、本地 ollama；无外部席位时可退回 Claude subagents
- 支持辩论、专家角色、自动上下文收集、图像输入、后台任务与答案导出
- 发送前需确认，答案面板逐席位展示状态并可重试

## 适用场景

- 架构决策前对比多个模型对同一问题的看法
- 调试陷入僵局时引入第二意见或让席位互相挑战
- 安全评审前让多个代理并行审查
- 框架选型时收集多方建议再综合判断

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code plugin that asks AI coding agents the same question in
> L75: Each provider answers independently. Claude writes a synthesis of their

## 星数曲线

```mermaid
xychart-beta
    title "hex/claude-council 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 895 --> 979
    line [914, 915, 916, 902, 923, 929, 930, 933, 936, 937, 941, 943, 945, 946, 948, 952, 954, 960, 965, 966, 969, 970, 972]
```

2026-10-31 914 → 2026-12-03 972（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `875e198aadee` · [字段定义](../../DATASET.md)*
