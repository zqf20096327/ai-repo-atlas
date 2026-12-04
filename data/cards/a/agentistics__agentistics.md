# agentistics/agentistics

⭐ 49 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/agentistics/agentistics) · [官网](https://agentistics.com.br) · 个人维护

**本机分析 AI 编码助手使用数据的仪表盘**

读取 Claude Code、Codex CLI、Gemini CLI、Copilot CLI、Antigravity、Kimi Code 六种 AI 编码助手写入磁盘的会话数据，在本地计算 token、成本、会话与 agent 活动指标，不做外发连接。提供 Web 仪表盘、终端 TUI、CLI 控制中心、MCP 服务器与 OpenTelemetry 导出；按三层定价表计算成本；可选归档模式保留被助手定期删除的历史。Linux/macOS 经脚本或 npm 安装，Windows 提供 .msi/.exe。许可为 FSL-1.1-ALv2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行追踪 6 种 AI 编码助手的 token、成本与 agent 指标
- 单机模式不发起任何出站连接，数据不上传
- 三层定价来源（内置表/LiteLLM 社区数据/厂商页面）合并计算成本
- 提供 MCP 服务器、Nay 聊天面板与 OpenTelemetry 导出

## 适用场景

- 统计我各 AI 编码助手的 token 花费与预算预测
- 按 git 仓库和模型对比不同助手的使用情况
- 保留 Claude Code 定期清理删除的会话历史
- 把使用指标导出到 Grafana 或 Datadog

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L34: agentistics reads what your AI coding assistants already write to disk and turns it into
> L38: It tracks **six harnesses** side by side:
> L233: The **MCP server** exposes the same analytics as structured tools (summary, harnesses, projects,

## 星数曲线

```mermaid
xychart-beta
    title "agentistics/agentistics 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-04"]
    y-axis "stars" 45 --> 50
    line [46, 49, 49]
```

2026-11-01 46 → 2026-12-04 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7dc34ffb3953` · [字段定义](../../DATASET.md)*
