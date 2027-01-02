# nidacademy/koorapress-plugin

⭐ 4 · PHP · GPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/nidacademy/koorapress-plugin) · [官网](https://www.kooraupdates.com) · 组织维护

**WordPress 插件：把足球 RSS 源用 AI 改写成原创新闻文章**

面向 WordPress 站点的免费插件（PHP 7.4+，需 WordPress 6.0+）：监控足球 RSS 源，将报道同一事件的新闻聚类分组，每条事件调用 OpenRouter 上的模型生成一篇原创文章，输出符合 Rank Math SEO 字段（标题、meta、焦点关键词、slug 等）的内容，并在用户自己的服务器上生成带品牌信息的特色图片。提供源管理、发布控制（草稿/定时）、活动日志与 GitHub 版本更新检查。写作费用按 OpenRouter 计费，默认提示词方法改写自 claude-blog 与 FLOW 提示词库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS 事件聚类分组，每事件生成一篇原创文章并附反抄袭检查
- 支持 OpenRouter 上的任意模型（Claude/GPT/Gemini/Llama 等）并带价格浏览
- 自动填写 Rank Math SEO 字段并提供 'Fix with AI' 修复
- 特色图片在本服务器生成，不调用图片 API

## 适用场景

- 运营足球新闻站时从多个 RSS 源自动产出稿件
- 为自动生成的文章批量填充 Rank Math SEO 字段
- 管理多源、多模型的定时自动发布流水线

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: **KooraPress Plugin** (formerly Koora AutoWriter) is a free WordPress plugin that watches football RSS feeds, group
> L45: |✍️ **Original articles**|Written from the full source text with fact-only rules and an anti-copying check, in a pl

## 星数曲线

```mermaid
xychart-beta
    title "nidacademy/koorapress-plugin 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0fef834b3ff6` · [字段定义](../../DATASET.md)*
