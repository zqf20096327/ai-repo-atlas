# furqan4545/yummyseo

⭐ 4 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/furqan4545/yummyseo) · [官网](https://yummyseo.com) · 个人维护

**给站长做 SEO 全站审计并用自有 AI 修复问题**

一个开源 SEO 站点审计服务：在 yummyseo.com 输入网址即可爬取最多 100 页（免费），按 33 项检查分三级输出每个页面的标题、链接、canonical、内容等问题清单。每次审计附带 5 页免费 AI 分析，可将报告一键复制为 prompt 交给 Claude Code、Cursor、ChatGPT 等执行修复；应用内 AI 页数按包付费（$1 起一次性付费）。同时以 Claude Code 插件与 MCP 服务器形式分发，支持本地自托管（Cloudflare Workers + D1），MIT 许可，为 OpenSEO 的 fork。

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

- 每页 33 项检查，分 Serious/Warnings/Notices 三级报告问题与修复说明
- 报告一键复制为 prompt，交由用户自有 AI（Claude Code/Cursor/ChatGPT）执行修改
- 提供 Claude Code 插件与 MCP 工具（run_site_audit、get_audit_issues 等）
- 可本地自托管：TanStack Start + Cloudflare Workers + D1，MIT 许可

## 适用场景

- 上线前免费审计整站找出 SEO 问题
- 把审计报告贴给 Claude Code 让 AI 直接改站点文件
- 自托管部署私有 SEO 审计服务

## 场景标签

 · 领域:网站运营/SEO 工具

## 证据(README 行号)

> L3: **A free SEO site audit with AI analysis. Type your website, see every problem on every page, then let your own AI f
> L59: YummySEO never asks for your WordPress, Webflow or Shopify login. It finds and explains the problems. Your own AI m

## 星数曲线

```mermaid
xychart-beta
    title "furqan4545/yummyseo 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `ae341315e782` · [字段定义](../../DATASET.md)*
