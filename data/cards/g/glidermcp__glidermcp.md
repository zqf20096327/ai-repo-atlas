# glidermcp/glidermcp

⭐ 19 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/glidermcp/glidermcp) · [官网](https://glidermcp.com) · 组织维护

**为编程 agent 提供 C#/.NET 等代码分析工具的 MCP 服务器集**

本仓库提供一组面向 coding agent 的本地 MCP 工具的产品插件与配置模板：Glider 负责 C#/.NET 代码导航、诊断、分析与重构，TGlider 覆盖 TypeScript/JavaScript，另有 Scout、JGlider、Keep、GliderTrace 等产品。各产品以插件形式接入 Claude Code 与 Codex CLI 等 MCP 客户端，并提供专用 skill 与专家 agent。代码在本地处理；仓库本身不含服务器实现，产品包有独立许可条款，未来包发布 90 天后过期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Glider 提供 C#/.NET 导航、诊断、分析、编辑与重构
- TGlider 支持 TypeScript/JavaScript 导航与分析
- 提供 Claude Code 与 Codex CLI 插件安装方式
- 代码在本地处理，服务器不含实现于本仓库

## 适用场景

- 让 Claude Code 等 MCP 客户端分析并重构 C#/.NET 项目
- 在 agent 工作流中对 TypeScript/JavaScript 代码做导航与编辑
- 本地运行代码分析工具以处理私有代码库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Local tools for coding agents. Start with **Glider** to navigate, analyze, edit, and refactor C#/.NET code through M
> L18: Each product connects independently to your MCP client. Choose its installation guide for requirements, connection 

## 星数曲线

```mermaid
xychart-beta
    title "glidermcp/glidermcp 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-29 18 → 2026-12-28 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d70cb317c71d` · [字段定义](../../DATASET.md)*
