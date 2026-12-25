# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**为使用 AI 工具的团队提供 AI 支出审计与 agent 安全扫描**

包含两个工具：一是 AI spend 的只读 MCP 服务器及 Claude Code 插件，将 Anthropic、OpenAI、Gemini API 与 Claude Code、Codex、Cursor 等工具的支出按团队和个人汇总，生成按工作量排序的降本建议，并支持用自然语言查询支出；二是本机离线运行的 Agent Security Scan（traxagent scan），对 Claude Code、Cursor、Windsurf、Gemini CLI 等的配置做 43 项检查，输出 100 分制评分、SARIF/JSON 结果与修复清单。MCP 服务器依赖 TraxAgent 付费计划，$100/月支出以内免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 MCP 服务器，可在 Claude、ChatGPT、Cursor、VS Code、Gemini CLI、Codex 及任意 MCP 客户端中使用
- 跨多个厂商 API 与工具 seat 的 AI 支出按团队/个人汇总，夜间拉取
- Agent Security Scan 在本机离线运行，43 项检查输出评分与修复排序
- 免费路径：上传 usage CSV 审计、curl 一行快速扫描、示例数据 demo

## 适用场景

- 想知道团队各成员在不同 AI 工具上花了多少钱、哪些支出可削减
- 检查开发者的 Claude Code/Cursor 等 agent 配置是否存在密钥泄露或越权访问
- 在 CI 中用 SARIF 输出跟踪 agent 安全评分
- 对比不同模型在自身任务上的成功率与每次成功成本

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: # TraxAgent: AI spend and agent security for your AI tools
> L12: |**Covers**|Claude, OpenAI and Gemini APIs, Claude Code, Codex, Cursor, seats|Claude Code, Claude Desktop, Cursor, 
> L166: *A free security audit of your AI agents: 43 checks, ranked fixes, live blocking with `traxagent guard`. Runs on y

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244, 244]
```

2026-12-19 246 → 2026-12-25 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `191d67b0bba4` · [字段定义](../../DATASET.md)*
