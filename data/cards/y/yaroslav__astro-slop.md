# yaroslav/astro-slop

⭐ 16 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yaroslav/astro-slop) · [官网](https://yaroslav.io/opensource/astro-slop) · 个人维护

**Astro 站点为 LLM 生成页面 Markdown 版本的集成**

一个 Astro 集成插件，为站点的每个页面提供 Markdown 输出：用户按示例编写 .md.ts 端点导出 Markdown，集成自动注入 rel=alternate 与 rel=describedby 发现链接、汇总生成 /llms.txt 与 /llms-full.txt，并在 dev/SSR 下支持 text/markdown 内容协商。提供 md 标签模板、cleanMdx、fromHtml（经 Defuddle 做正文提取与 HTML→Markdown 转换）等六个导出。面向使用 Astro 构建站点、希望内容可被 LLM 读取的开发者；不支持零配置自动转换全部 HTML 的自上而下方式，需手写端点。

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

- 每页 .md 端点 + 自动汇总的 /llms.txt 与 /llms-full.txt
- rel=alternate/describedby 发现链接，以 <link> 标签与 HTTP Link 头输出
- Accept 头内容协商：偏好 text/markdown 的请求重定向到 .md
- md 标签模板、cleanMdx 与基于 Defuddle 的 fromHtml 转换

## 适用场景

- 让博客文章有 .md 姊妹页供 LLM 抓取
- 为站点生成符合 llmstxt.org 规范的索引
- RSS 阅读器/爬虫等客户端自动获得 Markdown 版本

## 场景标签

 · 领域:Web 开发工具/LLM 内容分发

## 证据(README 行号)

> L5: Content slop for LLMs to slurp. The most complete and flexible Astro integration for LLMs and generating markdown ve
> L11: - Discovery links per the llmstxt.org v2 spec: `rel="alternate"` for each page's markdown, `rel="describedby"` for 

## 星数曲线

```mermaid
xychart-beta
    title "yaroslav/astro-slop 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-28 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `de8363098552` · [字段定义](../../DATASET.md)*
