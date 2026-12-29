# prodlint/prodlint

⭐ 15 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/prodlint/prodlint) · [官网](https://prodlint.com) · 个人维护

**为 AI 生成的前端应用做上线前检查的零配置 CLI**

面向 vibe coding 场景的静态分析工具：对 AI 编码工具产出的 JavaScript/TypeScript 代码运行 52 条规则，覆盖安全（27 条）、可靠性（11 条）、性能（6 条）与 AI 质量（8 条）四类问题，如幻觉依赖、硬编码密钥、缺失鉴权、未校验的 server actions。零配置、不调用 LLM，基于 Babel AST 解析并带框架感知与 monorepo 支持，输出评分与修复建议。以 npm 包形式提供，可作 CLI、MCP server 与 GitHub Action 使用，Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 52 条规则覆盖安全/可靠性/性能/AI 质量四类检查
- 零配置、无 LLM 调用，基于 Babel AST 解析降低误报
- 提供 GitHub Action、SARIF 上传与基线增量扫描
- 可作为 MCP server 在 Cursor、Claude Code 等编辑器内运行

## 适用场景

- 上线前检查 AI 编码工具生成的应用代码
- 在 CI 中对拉取请求做生产就绪度门禁
- 对既有项目建立基线后只拦截新增问题

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L9: Static analysis for vibe-coded apps. Flags the security, reliability, performance, and AI quality issues common in c
> L46: Node.js 18 or later.
> L245: ## MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "prodlint/prodlint 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1c7a65abe1e1` · [字段定义](../../DATASET.md)*
