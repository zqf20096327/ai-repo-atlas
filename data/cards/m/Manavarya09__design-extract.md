# Manavarya09/design-extract

⭐ 5,279 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Manavarya09/design-extract) · [官网](https://www.designlang.app) · 个人维护

**从任意网站提取设计系统的 CLI，供开发者与 AI 编辑器使用**

designlang 是一个 Node.js CLI：从网站提取 DTCG 设计令牌、Tailwind 配置、Figma 变量、shadcn/ui 主题、CSS 变量与 React 组件骨架，每次运行输出 17+ 个文件。附带的子命令包括：slop（通用度评分）、verify-ui（三断点品牌一致性检查，可接 CI）、site（整站爬取合成规范系统）、fidelity（克隆与原站的视觉+动效差异评分与修正计划）、dna（30 个确定性特征的排序与语料对比）。作为 Claude Code 插件（11 个斜杠命令）与 MCP 服务器分发，也可安装为 agent skill；--smart 模式可经 OpenAI 兼容接口接入外部模型。需 Node.js 20+，无账号无 API key，驱动一个 Chromium（或回退到已装 Chrome）。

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

- 一次提取 DTCG 令牌、Tailwind、Figma 变量、shadcn/ui 与 DESIGN.md 等多种输出
- slop/verify-ui/fidelity/dna 等基于测量的评分子命令，verify-ui 可在 CI 中以退出码门禁
- 以 Claude Code 插件（11 个斜杠命令）、MCP 服务器与 agent skill（40+ agents）形式分发
- 整站爬取按 token 覆盖率选出规范系统，OKLab 合并近似色，全确定性

## 适用场景

- 把竞品或参考网站的设计系统导出为 Tailwind/Figma 令牌直接使用
- 在 CI 中检查页面是否偏离品牌令牌（verify-ui 退出码门禁）
- 度量克隆站与原站的设计保真度并得到修正计划
- 让 AI 编辑器（Claude Code/Cursor/Windsurf）通过 MCP 工具读取实时网站设计

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: designlang: read any site’s design system, as tokens for Tailwind, Figma and your AI editor. npx designlang stripe.c
> L218: > Prefer raw MCP tools? The CLI ships an MCP server that extracts live URLs:
> L230: ## Atlas Cloud for `--smart`

## 星数曲线

```mermaid
xychart-beta
    title "Manavarya09/design-extract 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4892 --> 5314
    line [4927, 5022, 5045, 5060, 5078, 5088, 5100, 5119, 5137, 5153, 5161, 5173, 5183, 5187, 5195, 5209, 5222, 5224, 5230, 5236, 5242, 5253, 5264, 5273, 5274, 5279, 5279]
```

2026-11-08 4,927 → 2026-12-08 5,279（+352）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `54861a273497` · [字段定义](../../DATASET.md)*
