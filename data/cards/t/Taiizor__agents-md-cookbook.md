# Taiizor/agents-md-cookbook

⭐ 35 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Taiizor/agents-md-cookbook) · [官网](https://agents.md) · 个人维护

**给开发者的 AGENTS.md 模板套件与 CI 校验工具**

围绕 AGENTS.md 上下文文件的工具套件：提供 15 种技术栈的模板（TypeScript/Python/Go/Rust 等），附 agents-md-lint 在 CI 中按规则评分并阻断回归，以及 agents-md-migrate 将 CLAUDE.md/.cursorrules/GEMINI.md 一键转为 AGENTS.md。模板以 60-150 行、命令优先为编写规则，每条模板标注 Last verified 日期，并给出 14 款工具的读取兼容矩阵。通过 npm 发布两个 CLI，可用 bunx/npx 免安装运行。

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

- 15 种技术栈的 AGENTS.md 模板，均带 Last verified 日期
- agents-md-lint 在 CI 中评分并在回归时失败
- agents-md-migrate 将 CLAUDE.md/.cursorrules/GEMINI.md 转为 AGENTS.md
- 14 款编码代理工具的原生读取兼容矩阵

## 适用场景

- 为不同技术栈的仓库快速铺一套代理上下文文件
- 把散落的 CLAUDE.md、.cursorrules 合并为单一 AGENTS.md
- 在 CI 中防止 AGENTS.md 随项目演进失准

## 场景标签

 · 领域:开发者工具/编码代理配置

## 证据(README 行号)

> L16: `AGENTS.md` is a single Markdown file at your repo root that tells coding agents
> L171: - **`agents-md-lint`** — scores an `AGENTS.md` against the evidence-based rules
> L173: - **`agents-md-migrate`** — converts existing `CLAUDE.md` / `.cursorrules` /

## 星数曲线

```mermaid
xychart-beta
    title "Taiizor/agents-md-cookbook 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 36
    line [30, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-03 30 → 2027-01-01 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `497bc69e9fb3` · [字段定义](../../DATASET.md)*
