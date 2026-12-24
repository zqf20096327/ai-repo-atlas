# LexCraft-IT/mcp-legal-it

⭐ 37 · Python · MPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/LexCraft-IT/mcp-legal-it) · [官网](https://lexcraft-it.github.io/mcp-legal-it/) · 组织维护

**面向意大利法律从业者的 MCP 服务器，提供 233 个法律工具接入 Claude**

一个 Model Context Protocol 服务器与 Claude 插件，为使用 Claude 的意大利律师提供 233 个工具，覆盖法律计算（利息、ISTAN 重估、IRPEF、诉讼期限）、法规查询（Normattiva/EUR-Lex）、最高法院判例检索（Italgiure）、税务与行政判例、GDPR 合规文档生成等 37 个模块。数据源为官方数据库，注明地区性法律未覆盖。本地 stdio 运行，需 uv 作为唯一前置条件；支持 Claude Desktop（.mcpb）、Claude Code 插件、Docker HTTP 及任意 MCP 客户端，并提供面向 Codex CLI/ChatGPT 的 42 个技能 bundle。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 233 个工具覆盖 37 个模块：法规查询、判例检索、法律计算、GDPR 合规
- 数据取自官方来源（Normattiva、Italgiure、CeRDEF、CONSOB、ANAC 等）
- Legal Grounding Protocol：hook 验证引用的法条均有 cite_law() 支持
- 支持 Claude Desktop (.mcpb)、Claude Code 插件、Docker HTTP 端点及任意 MCP 客户端

## 适用场景

- 在 Claude 中查询意大利现行法规与最高法院判例全文
- 计算法定利息、诉讼期限、重估金额等法律数值
- 生成 GDPR 隐私声明、DPIA、数据泄露评估等合规文档
- 在 Codex CLI/ChatGPT 中通过技能 bundle 使用法律工作流

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L15: Un avvocato che usa Claude non dovrebbe cercare manualmente testi di legge, ricalcolare interessi o compilare infor
> L43: > **Claude Desktop "Cowork" (l'agente cloud) non è supportato.** Da giugno 2026 Cowork esegue i plugin in una VM cl
> L145: Il server MCP funziona anche fuori da Claude — ma Codex CLI e ChatGPT non

## 星数曲线

```mermaid
xychart-beta
    title "LexCraft-IT/mcp-legal-it 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-23 33 → 2026-12-24 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d76f531173b0` · [字段定义](../../DATASET.md)*
