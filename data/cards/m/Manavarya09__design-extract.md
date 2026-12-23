# Manavarya09/design-extract

⭐ 5,382 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Manavarya09/design-extract) · [官网](https://www.designlang.app) · 个人维护

**一行命令提取任意网站设计系统，供 Tailwind/Figma/AI 编辑器使用**

开源设计系统提取 CLI（npm 包 designlang）：用无头浏览器读取目标 URL 的实时 DOM，输出 17+ 文件——W3C DTCG tokens、Tailwind 配置、shadcn 主题、Figma 变量、动效 tokens、DESIGN.md 与提示词包。附 MCP server 供 Claude Code/Cursor 等编辑器调用，另提供整站爬取去重、克隆保真度测量、设计空间定位（dna）、generic 评分与 UI 品牌校验（可接 CI）等子命令。需 Node 20+，无需账号或 API key。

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

- npx 一条命令输出 DTCG tokens、Tailwind、shadcn、Figma 变量与提示词包
- 内置 MCP server 与 11 个 Claude Code 插件斜杠命令
- 整站爬取按覆盖率选出站点级 token，OKLab 合并近似色
- 克隆保真度评分（视觉像素差 + 动效对比）与修正计划

## 适用场景

- 把竞品或参考站的设计规范转成自己项目的 token 体系
- 让 Cursor/Claude Code 等 agent 基于提取的品牌 token 生成 UI
- 用 verify-ui/slop 在 CI 中校验页面是否符合品牌规范
- 测量克隆站与原站的视觉与动效保真度

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: **designlang is an open-source design system extractor.** It reads any live website's design system (colours, type,
> L27: **designlang** points a headless browser at any URL and reads the design system off the live DOM. One command emits
> L232: > Prefer raw MCP tools? The CLI ships an MCP server that extracts live URLs:

## 星数曲线

```mermaid
xychart-beta
    title "Manavarya09/design-extract 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5168 --> 5401
    line [5187, 5195, 5209, 5222, 5224, 5230, 5236, 5242, 5253, 5264, 5273, 5274, 5279, 5289, 5301, 5309, 5315, 5318, 5321, 5324, 5331, 5346, 5351, 5361, 5370, 5378, 5382]
```

2026-11-24 5,187 → 2026-12-23 5,382（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `5714cdb1c448` · [字段定义](../../DATASET.md)*
