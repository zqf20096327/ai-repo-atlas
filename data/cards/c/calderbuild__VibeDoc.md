# calderbuild/VibeDoc

⭐ 380 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/VibeDoc) · [官网](https://vibedoc-seven.vercel.app) · 个人维护 · 中文 README

**面向开发者的 PRD/架构图生成与后端代码缺口审计工具**

VibeDoc v2.0 是一个双向工具：其一，将现有后端代码（Python FastAPI/Flask/Django、JS/TS Express/Fastify/Hono/Next.js）解析为 Mermaid 架构图与 7 项确定性缺口检查（认证缺失、未校验载荷、硬编码密钥等），1 秒内完成且零 API key；其二，将产品想法编译为 SPEC.md/AGENTS.md/TASKS.md 等 agent 可直接消费的规格包。通过 FastAPI Web Studio、CLI CI 门禁（GitHub Actions 可用）与零依赖 stdio MCP server 三种形态提供，可选接入多家 LLM 做语义审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 项确定性缺口检查，<1s 且零 API key，附 file:line 引用与健康分
- 生成 SPEC.md/AGENTS.md/TASKS.md 规格 包，含 Mermaid 图与 .zip/.docx/.pdf 多格式导出
- 零依赖 stdio MCP server 暴露 3 个工具调用，适配 Claude Code/Cursor/Codex
- 6 级 provider 优先级链，无 key 时回退离线确定性模式

## 适用场景

- 把粗略产品想法编译成编码 agent 可执行的规格包
- CI 流程中设置审计阈值门禁，拦截高危后端缺口
- 把既有后端仓库映射为架构图并输出修复提示词
- 通过 MCP 在 Claude Code/Cursor 中调用架构分析工具

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: VibeDoc v2.0 closes both sides of that loop inside one zero-build FastAPI Web Studio, a CLI CI gate, and a zero-dep
> L56: The same Python core powers terminal workflows and agent tool calls:
> L63: VibeDoc never defaults to a paid OpenAI Platform key. When `VIBEDOC_PROVIDER=auto` (default), it selects the first 

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/VibeDoc 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 374 --> 381
    line [375, 376, 377, 378, 380, 380]
```

2026-12-16 375 → 2027-01-01 380（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `76e53315bc1e` · [字段定义](../../DATASET.md)*
