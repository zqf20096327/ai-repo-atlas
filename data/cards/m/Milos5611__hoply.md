# Milos5611/hoply

⭐ 21 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Milos5611/hoply) · [官网](https://hoply.dev) · 个人维护

**macOS 菜单栏应用：汇总 AI 编码 agent 的会话、用量与费用**

面向同时运行多个 AI 编码 agent 的开发者的 macOS 菜单栏应用：通过 hooks、OpenTelemetry、会话文件与 Prometheus 指标读取 Claude Code、Codex CLI、Copilot CLI、Antigravity CLI、Qwen Code 及本地/远程模型服务器的状态，按仓库分组展示实时会话、token 用量与 API 等价成本，提供用量历史、Claude/Codex 套餐限额追踪、预算告警、⌥Space 命令面板与只读 MCP 服务器（四个工具）。数据保留在本地。需 macOS 14+，iPhone 版为单独付费应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按仓库分组展示多个 agent 的实时会话状态（含 token、成本、上下文窗口）
- 追踪 Claude 5小时/每周窗口与 Codex 套餐限额，提供燃速与重置预测
- 支持 vLLM、llama.cpp、Ollama、LM Studio 等 OpenAI 兼容模型服务器的指标展示
- 内置只读 MCP 服务器，agent 可查询会话、费用、限额与预算

## 适用场景

- 同时开多个编码 agent 时统一查看哪个会话在等我处理
- 按项目、模型、日期追踪各 agent 的 token 花费
- 监控本地模型服务器的吞吐与队列
- 监控 Claude/Codex 套餐用量避免触及限额

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A Mac menu bar app that shows what your AI coding agents are doing, what they cost, and when they need you.**
> L8: people who run several agents at once and would rather not keep checking terminals. Everything stays on your Mac.
> L105: - **An MCP server for your agents.** Claude Code, Codex CLI, Copilot CLI and Antigravity CLI can ask Hoply what

## 星数曲线

```mermaid
xychart-beta
    title "Milos5611/hoply 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a4a916489fd7` · [字段定义](../../DATASET.md)*
