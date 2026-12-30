# ollygarden/opentelemetry-agent-skills

⭐ 135 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/ollygarden/opentelemetry-agent-skills) · [官网](https://ollygarden.com/resources/agent-skills) · 组织维护

**给 AI 编码代理提供 OpenTelemetry 知识的技能集**

一组遵循 Agent Skills 规范的开源技能包，向 Claude Code、Cursor、Codex、GitHub Copilot 等编码代理提供 OpenTelemetry 知识：覆盖 Go/Java/JavaScript/Python/.NET/Ruby/浏览器的 SDK 配置、Collector 组件与 OTTL、语义约定、版本升级等 20 个技能。设计为 token 高效的检索结构（查找表、索引与指向上游文档的脚本），内容随上游演进保持更新；自身定位为非规范性（non-opinionated）。提供 skills CLI、Claude Code 插件市场与 GitHub Packages npm 三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个技能覆盖多语言 SDK、Collector、OTTL、语义约定与升级评估
- 面向代理检索优化：小型查找表与指向上游真源的脚本，答案随项目演进保持最新
- 遵循 Agent Skills 规范，兼容任何支持该规范的代理
- 提供 skills CLI、Claude Code 插件市场、npm 包三种安装路径

## 适用场景

- 让编码代理在写代码时查询准确的 OpenTelemetry 配置与语义约定
- 排查与迁移 Span Event 到 Logs API 等弃用变更
- 评估 OpenTelemetry SDK/Collector 升级路径与兼容性

## 场景标签

 · 领域:可观测性/开发工具

## 证据(README 行号)

> L6: OllyGarden Agent Skills for OpenTelemetry are open source skills that give coding agents such as Claude Code, Cursor
> L10: They are designed for **token-efficient, agent-friendly retrieval**: small fetch tables, lookup indexes, and script
> L44: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "ollygarden/opentelemetry-agent-skills 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-28", "2026-12-30"]
    y-axis "stars" 125 --> 136
    line [126, 127, 128, 130, 131, 132, 134, 135, 135]
```

2026-12-01 126 → 2026-12-30 135（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4958dc0e0cee` · [字段定义](../../DATASET.md)*
