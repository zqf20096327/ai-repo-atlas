# Manavarya09/design-extract

⭐ 5,289 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Manavarya09/design-extract) · [官网](https://www.designlang.app) · 个人维护

**一条命令提取任意网站设计系统，输出 tokens 供 AI 编辑器使用**

开源设计系统提取器：用 headless 浏览器读取任意在线网站的 colours、type、spacing、radii、shadows、motion 与组件结构，输出 W3C DTCG tokens、Tailwind config、shadcn 主题、CSS/Figma variables、DESIGN.md 文件与提示词包等 17+ 文件。附带 MCP server 与 Claude Code 插件（11 个斜杠命令），使 Cursor、Claude Code 等 agent 按品牌风格生成 UI；另提供整站爬取、克隆保真度评分、WCAG 对比度检查与设计 DNA 排序等子命令。需 Node.js 20+，无需账号与 API key。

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

- 一条 npx 命令输出 DTCG tokens、Tailwind、shadcn、Figma variables 等 17+ 文件
- 内置 MCP server 与 Claude Code 插件（11 个斜杠命令）供 agent 调用
- slop/verify-ui/fidelity/dna 等子命令提供通用度评分、品牌一致性校验与克隆保真度度量
- 可注册为 agent skill（40+ agents）

## 适用场景

- 提取竞品或参考网站的设计 tokens 用于自己的前端项目
- 让 Cursor/Claude Code 生成符合目标品牌风格的 UI
- 在 CI 中校验界面与品牌规范的一致性（drift 时退出码 1）
- 度量克隆站点与原站的视觉与动效保真度

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L19: **designlang is an open-source design system extractor.** It reads any live website's design system (colours, type,
> L27: **designlang** points a headless browser at any URL and reads the design system off the live DOM. One command emits
> L42: Needs Node.js 20 or later. No account, no API key.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `761ad40fd44f` · [字段定义](../../DATASET.md)*
