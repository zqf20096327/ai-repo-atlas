# templatesgrokbot/templatesgrokbot.com

⭐ 34 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/templatesgrokbot/templatesgrokbot.com) · [官网](https://templatesgrokbot.com/) · 个人维护

**面向各职业用户的 11,000+ Grok Bot 模板库，支持 MCP 接入**

一个收录 11,094 个 Grok Bot 模板的仓库，按 21 个职业领域和 27 类工作组织，覆盖数据分析、研究、写作、编码等类别。使用方式为三步：选择模板、复制 .md 文件、作为首条消息粘贴进 Grok Bot，Bot 按模板中的 Identity/Capabilities/Boundaries 等段落自行配置。整库可通过官方 MCP 服务器供 agent 检索（templates_for_job、get_template 等工具），MCP 接入与按职业匹配模板属付费 job plan（$29/年），模板本身全部免费。4,575 个模板改编自他人开源作品并保留原许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11,094 个模板按 21 个职业领域、27 类工作双层组织
- 模板含固定结构：Identity/Capabilities/Connectors/Boundaries/First run 等段落
- 提供 catalog.json、网站 API 与 llms.txt 供开发者和 agent 读取
- MCP 服务器支持按关键词/职业/类别检索整个目录

## 适用场景

- 按我的职业找到现成的 AI agent 模板并安装到 Grok Bot
- 让我的 agent 通过 MCP 自动检索和调用模板目录
- 为团队每个岗位搭建一组协作的 AI agent

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A library of 11,000+ ready-made Grok Bot templates
> L147: Each file starts with front matter (name, job fields, kinds of work, a link to its page, and where it was adapted 
> L162: - **catalog.json**: every template with its slug, name, tagline, job fields, kinds of work, file path and URL.

## 星数曲线

```mermaid
xychart-beta
    title "templatesgrokbot/templatesgrokbot.com 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-23"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34]
```

2026-11-24 32 → 2026-12-23 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ec290f4f5eba` · [字段定义](../../DATASET.md)*
