# vishalhabib99/mcp-doctor

⭐ 31 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vishalhabib99/mcp-doctor) · [官网](https://vishalhabib99.github.io/mcp-doctor/) · 个人维护

**给 MCP 服务器开发者用的评测与护栏 CLI**

面向 AI agent 所调用 MCP 工具的评测与护栏工具：静态 lint（不运行代码）、`--fix` 自动修复（如 None 默认类型、缺失参数文档、裸 except）、fuzz 模糊测试、SHIP/FIX-FIRST/BLOCK 发布裁决，以及生产环境 guard 拦截假成功调用与提示注入泄密。支持 Python/TypeScript/Go/Rust，可运行于 CI（GitHub Action）、浏览器（Pyodide）、issue bot，并作为 Claude Code、Codex、Cursor 插件。`--llm` 选项可用本地 Ollama 模型生成参数描述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态扫描不运行代码，输出质量与安全两项分开评分
- --fix 仅做无人工判断风险的修复，写盘前重新解析文件
- fuzz 与 verdict 给出 SHIP/FIX-FIRST/BLOCK 发布裁决
- guard 前置拦截假成功调用与提示注入泄密，可接入任意 MCP 服务器

## 适用场景

- 发布 MCP 服务器前检查坏输入处理与参数 schema 问题
- CI 中对每次 PR 评分并阻止分数下降的合并
- 生产环境为 agent 调用加护栏，捕获虚报成功的写入

## 场景标签

`模型评测` `网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Evals and guardrails for AI agents and the MCP tools they call.** Lint, fuzz and guard a server to catch what brea
> L5: An agent is only as reliable as the tools it calls, and most MCP servers ship unchecked: tools with no description, 

## 星数曲线

```mermaid
xychart-beta
    title "vishalhabib99/mcp-doctor 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 15 --> 32
    line [16, 31]
```

2026-12-21 16 → 2026-12-23 31（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b3e2c27d0693` · [字段定义](../../DATASET.md)*
