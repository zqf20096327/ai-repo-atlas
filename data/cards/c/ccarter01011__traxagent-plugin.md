# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**面向 AI 团队的支出审计与 agent 安全扫描工具（Claude Code 插件）**

包含两个工具：一是 AI 支出审计，通过只读 MCP 服务器聚合 Anthropic/OpenAI/Gemini API、Claude Code、Codex、Cursor 等多个渠道的花费，按团队和个人统计，由 AI 生成排序的省钱建议并给出每月节省金额；二是 Agent 安全扫描（TraxAgent Scan CLI），本机离线运行 38 项检查，扫描 Claude Code、Cursor、Windsurf 等配置中的密钥泄露、文件系统越权、MCP 风险等问题，输出 0-100 评分与 JSON/SARIF。插件 MIT 许可，MCP 服务器为付费计划（月花费 100 美元内免费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 MCP 服务器，支持 Claude、ChatGPT、Cursor、VS Code 等客户端
- 按团队/个人聚合多厂商 AI 支出并生成按难度排序的成本优化建议
- 本机离线安全扫描：38 项检查、评分分级、live blocking 的 guard 命令
- 免费审计路径：上传用量 CSV、demo 数据、curl 一行扫描均无需账号

## 适用场景

- 向 AI 助手提问各团队上月 AI 花费及应优先执行的成本削减项
- 对比不同模型在同类任务上的成功率与每次成功成本
- 在 CI 中扫描开发者的 agent 配置并输出 SARIF 报告
- 检查无人认领的 API key 和 30 天未使用的密钥

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L27: Your teams may pay for AI in 5 places or more: the Anthropic, OpenAI and Gemini APIs, Claude Code or Codex, Cursor,
> L166: *A free security audit of your AI agents: 38 checks, ranked fixes, live blocking with `traxagent guard`. Runs on y

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244, 244]
```

2026-12-19 246 → 2026-12-23 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e629402117e2` · [字段定义](../../DATASET.md)*
