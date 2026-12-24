# templatesgrokbot/templatesgrokbot.com

⭐ 34 · MIT · 推送 2026-12-23 · [GitHub](https://github.com/templatesgrokbot/templatesgrokbot.com) · [官网](https://templatesgrokbot.com/) · 组织维护

**给各职业用户的 Grok Bot 即用型模板库（11,000+ 条）**

按职业领域（21 类）与工作类型（27 类）组织的 Grok Bot 模板仓库，每个模板为 Markdown 文件，含 Identity/Capabilities/Connectors/Boundaries/First run 等固定章节。用户复制模板内容作为新 Grok Bot 的首条消息即可完成设置。付费 job plan（$29/年）提供按职位匹配模板、MCP 服务器接入与每周更新检查；全部模板本身免费使用。仓库由在线目录生成，另有 catalog.json 与网站 API 供程序化访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11,000+ 模板按 21 个职业领域、27 种工作类型双维度组织
- MCP 服务器提供 templates_for_job / get_template / search_templates / list_categories 四个工具
- 模板固定结构：Identity、Capabilities、Connectors、Boundaries、First run、Routines
- 提供 catalog.json、网站 API 与 llms.txt 供开发者和 agent 读取

## 适用场景

- 按我的职业查找并安装一组现成的 AI agent 模板
- 让我的 Grok Bot 通过 MCP 自行搜索和获取模板
- 为团队每个成员配置匹配其工作的 bot 组

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A library of 11,000+ ready-made Grok Bot templates
> L147: Each file starts with front matter (name, job fields, kinds of work, a link to its page, and where it was adapted 
> L162: - **catalog.json**: every template with its slug, name, tagline, job fields, kinds of work, file path and URL.

## 星数曲线

```mermaid
xychart-beta
    title "templatesgrokbot/templatesgrokbot.com 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-25 32 → 2026-12-24 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5937669773d` · [字段定义](../../DATASET.md)*
