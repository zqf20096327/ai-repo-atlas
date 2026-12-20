# ai-guard-dev/eslint-plugin-ai-guard

⭐ 21 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) · [官网](https://getaiguard.dev) · 组织维护

**检测 AI 生成 JS/TS 代码缺陷的 ESLint 规则集与 CI 门禁**

面向 AI 辅助开发的 JavaScript/TypeScript 安全层：提供 33 条确定性 ESLint 规则（安全/可靠性/异步/AI 模式四类）与 4 个预设，附 CLI、GitHub Action（SARIF 2.1.0）与 pre-commit 门禁。检查测试削弱（跳过/删除用例、压低覆盖率）、npm/PyPI 包名真实性（防 slopsquatting）与恶意版本（经 OSV），并内置 MCP server 与 Claude Code/Cursor/Codex hooks，把发现回传给 agent。基于 AST、本地运行，MIT 许可。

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

- 33 条确定性 AST 规则，覆盖硬编码密钥、浮动 Promise、空 catch、SQL 拼接等
- integrity 检查识别被削弱的测试、被压低的 lint/覆盖率设置与 CI 步骤删除
- verify-deps 拦截 npm/PyPI 上不存在的包名、typosquat 与 OpenSSF 标记的恶意版本
- 提供 9 工具的 MCP server 与 Claude Code/Cursor/Codex hooks

## 适用场景

- 在 CI 中拦截 AI 助手写入的安全与异步缺陷
- 检测 PR 中被跳过或删除的测试与降低的检查门槛
- 阻断依赖清单中不存在或被标记为恶意的包
- 在 agent 编码过程中实时回传问题并中断一次收尾

## 场景标签

 · 领域:开发者工具/代码质量与安全

## 证据(README 行号)

> L7:  Deterministic AST safety layer and CI guardrails for AI-assisted JavaScript and TypeScript code.
> L29: - **ESLint plugin** with 33 deterministic rules and 4 presets (`recommended`, `strict`, `security`, `agent`)
> L34: - **Hooks for Claude Code, Cursor and Codex** (`ai-guard init-hooks`): findings go back to the agent as it works, a

## 星数曲线

```mermaid
xychart-beta
    title "ai-guard-dev/eslint-plugin-ai-guard 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a11ae5b1774b` · [字段定义](../../DATASET.md)*
