# ccarter01011/traxagent-plugin

⭐ 244 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ccarter01011/traxagent-plugin) · [官网](https://ccarter01011.github.io/traxagent-plugin/) · 个人维护

**AI 花费审计与 agent 安全扫描的 MCP 服务器与 CLI**

提供两个只读工具：一是 AI 花费审计，聚合 Anthropic、OpenAI、Gemini API、Claude Code、Codex、Cursor 及席位费用，按团队/个人汇总并给出节省建议；二是 Agent Security Scan，本地离线扫描 Claude Code、Cursor、Windsurf、Gemini CLI 与 MCP 配置中的风险访问（如明文密钥、过宽文件系统权限），评分并列出修复项，输出 JSON/SARIF 供 CI 使用。本仓库为 Claude Code 插件，同一 MCP 服务器可用于其他客户端。MCP 服务器在 TraxAgent 付费计划内，免费额度至每月 $100 AI 花费。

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

- 聚合多家 API 与工具的 AI 花费，按团队/人/模型拆分并给出节省计划
- 本地离线扫描 7 类 agent 配置，28 项检查，评分与修复建议排序
- 只读 MCP 服务器，支持 OAuth 接入 Claude/ChatGPT/Cursor/VS Code 等客户端
- JSON 与 SARIF 输出、CI 退出码、每周规则更新

## 适用场景

- 按团队盘点各 AI 供应商的月度花费并制定降本计划
- CI 中扫描开发者机器上的 agent 配置以发现密钥泄漏风险
- 为工程师设置 AI 花费上限并在达到阈值时预警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Two open tools for teams that build with AI.** See who spent your AI budget and what to fix, and check your agents
> L12: |**Covers**|Claude, OpenAI and Gemini APIs, Claude Code, Codex, Cursor, seats|Claude Code, Claude Desktop, Cursor, 
> L164: **Find the risky access in your AI agents before someone else does.** Developers' Claude Code, Cursor, Windsurf, G

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-plugin 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 243 --> 247
    line [246, 245, 244]
```

2026-12-19 246 → 2026-12-21 244（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `df44630e1ae4` · [字段定义](../../DATASET.md)*
