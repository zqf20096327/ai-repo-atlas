# agoodway/html2markdown

⭐ 39 · Elixir · MIT · 推送 2026-12-13 · [GitHub](https://github.com/agoodway/html2markdown) · 个人维护

**给开发者的 Elixir HTML 转 Markdown 库，过滤非正文元素**

Elixir 编写的 HTML→Markdown 转换库，面向内容提取场景：移除导航、广告、脚本等非正文元素，支持 HTML5 语义标签、表格转 Markdown、HTML 实体解码，并可配置过滤规则（如指定导航 CSS 类、非正文标签）。通过 Hex.pm 依赖引入，README 给出网页抓取、内容迁移、HTML 邮件清理三类用法示例，覆盖标题、列表、链接、图片、代码块、引用等元素。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动移除导航、广告等非正文元素的内容提取
- HTML 表格转 Markdown 表格与实体解码
- 可配置过滤行为（navigation_classes、non_content_tags）
- 通过 mix.exs 依赖引入，支持 Elixir 1.15-1.17 / OTP 25-27

## 适用场景

- 抓取网页后提取正文为 Markdown
- 将存量 HTML 博客内容迁移为 Markdown
- 清理 HTML 邮件为纯文本存储

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Convert HTML to clean, readable Markdown. Designed for content extraction, this library handles common HTML patterns
> L33: - **Smart Content Extraction**: Automatically removes navigation, ads, and other non-content elements

## 星数曲线

```mermaid
xychart-beta
    title "agoodway/html2markdown 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-21 39 → 2026-12-20 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b2e10b3d6ac2` · [字段定义](../../DATASET.md)*
