# Manavarya09/design-extract

⭐ 5,449 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Manavarya09/design-extract) · [官网](https://www.designlang.app) · 个人维护

**从任意网站提取设计系统 token 的 CLI，供 AI 编辑器使用**

开源设计系统提取器：用无头浏览器读取任意在线网站的色彩、字体、间距、圆角、阴影、动效与组件，输出 W3C DTCG token、Tailwind 配置、shadcn 主题、CSS/Figma 变量与提示词包。附带 MCP server 将结果提供给 AI 编辑器，另提供整站爬取合成、克隆保真度评分、30 维设计特征定位与 WCAG 对比度检查等子命令。需要 Node.js 20+，无需账号或 API key。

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

- 一条命令输出 17+ 文件：DTCG token、Tailwind、shadcn、Figma 变量、DESIGN.md、提示词包
- 内置 MCP server 与 Claude Code 插件（11 个 slash 命令），可被 AI 编辑器直接调用
- 整站爬取按页面覆盖率选举全站 token，OKLab 合并近似色，输出一致性评分
- fidelity/dna 子命令提供克隆像素与动效对比评分及 30 维特征百分位定位

## 适用场景

- 提取竞品或参考网站的设计规范生成前端主题
- 让 Cursor/Claude Code 等 agent 基于提取的 token 生成符合品牌的 UI
- 在 CI 中用 verify-ui/fidelity 门禁检查界面是否偏离品牌基准
- 对整站做设计一致性审计与离群项整理

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: **designlang is an open-source design system extractor.** It reads any live website's design system (colours, type,
> L22: npx designlang stripe.com      # free, MIT, no account, Node 20+
> L232: > Prefer raw MCP tools? The CLI ships an MCP server that extracts live URLs:

## 星数曲线

```mermaid
xychart-beta
    title "Manavarya09/design-extract 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5246 --> 5467
    line [5264, 5273, 5274, 5279, 5289, 5301, 5309, 5315, 5318, 5321, 5324, 5331, 5346, 5351, 5361, 5370, 5378, 5382, 5395, 5401, 5404, 5422, 5430, 5443, 5444, 5449, 5449]
```

2026-12-04 5,264 → 2027-01-02 5,449（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `669a92ed95f3` · [字段定义](../../DATASET.md)*
