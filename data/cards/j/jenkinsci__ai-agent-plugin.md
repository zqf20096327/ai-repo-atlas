# jenkinsci/ai-agent-plugin

⭐ 21 · Java · MIT · 推送 2026-12-14 · [GitHub](https://github.com/jenkinsci/ai-agent-plugin) · [官网](https://plugins.jenkins.io/ai-agent/) · 组织维护

**Jenkins 插件：在 CI 流水线中运行多种 AI 编码 Agent 的构建步骤**

为 Jenkins 提供 `Run AI Agent` 可复用构建步骤，可在 Freestyle 任务或 Pipeline（`aiAgent(...)`）中运行 9 种自主编码 Agent。关键机制：按 Agent 的 JSON/stream-json 输出格式解析对话流并在构建页实时展示（含工具调用与 thinking 块）、从日志提取 token/成本/时长统计、可选的工具执行前人工审批门，以及 YOLO 模式跳过确认。Agent CLI 需预先安装在 Jenkins 节点上并配置凭据；插件自述其工具控制不是 OS 沙箱，建议使用隔离节点。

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

- 支持 9 种编码 Agent：Claude Code、Codex CLI、Cursor Agent、OpenCode、Antigravity CLI、Grok Build、Pi、Oh My Pi、Kiro CLI
- 构建页内嵌实时对话流，结构化展示助手消息、工具调用与 thinking 块
- 从 Agent 日志提取 token 数量、成本与时长统计
- 可选审批门：工具执行前暂停构建等待人工审核

## 适用场景

- 在 Jenkins 流水线中让编码 Agent 修复失败的测试
- 让 Agent 审查仓库并提出清理 PR 建议
- CI 中记录每次 Agent 运行的 token 与成本数据
- 通过审批门对 Agent 工具调用做人工把关

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A Jenkins plugin that adds a reusable **Run AI Agent** build step for running autonomous coding
> L15: - **Reusable build step** — add `Run AI Agent` to Freestyle jobs or Pipeline via `aiAgent(...)`.
> L25: ## Supported Agents

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/ai-agent-plugin 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4996b1d1fec8` · [字段定义](../../DATASET.md)*
