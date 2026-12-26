# Hela-Ecosystem/designer-mcp

⭐ 20 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hela-Ecosystem/designer-mcp) · [官网](http://demo-designer.glassgallery.my.id/) · 组织维护

**面向 AI 客户端的设计类 MCP 服务器，提供 UI/品牌设计工具**

以 Model Context Protocol 服务器形式（TypeScript，MIT 许可）提供设计能力：28 个规范工具覆盖 OKLCH 令牌生成（含自动深色模式派生）、37 项反模式质量门、6 轴自评、25 项 WCAG 2.1 无障碍审计、React/Vue/HTML 组件输出、CSS/SCSS 生成、motion.dev 与 anime.js 动画片段，以及基于 1,432 个真实 logo 库的品牌标志设计流程。使用方式是通过 MCP 客户端接入调用这些工具。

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

- 28 个规范工具覆盖设计令牌、审计、组件、动画、logo 五类
- 37 项反 slop 质量门 + 6 轴（P-H-E-S-R-V）自评打分机制
- WCAG 2.1 静态审计：25 项检查，返回 0–100 分与 A–F 等级
- 1,432 个真实 logo SVG 参考库检索与多格式导出

## 适用场景

- 在 Claude 等 MCP 客户端中调用工具生成符合设计系统的组件
- 对已有 HTML/CSS 做无障碍与设计质量审计
- 生成带自动深色模式的 OKLCH 设计令牌与 tokens.css
- 为品牌做 logo 设计流程：检索参考、渲染、导出交付集

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: A **Design-Theory-as-a-Service** Model Context Protocol (MCP) server for production-grade UI design. Unlike standar
> L5: > **Part of the HeLa MCP Ecosystem** — This server is **HeLa Phenotype (`hela-phenotype`)** — the _Design_ component

## 星数曲线

```mermaid
xychart-beta
    title "Hela-Ecosystem/designer-mcp 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-27 18 → 2026-12-26 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fc0d21689be3` · [字段定义](../../DATASET.md)*
