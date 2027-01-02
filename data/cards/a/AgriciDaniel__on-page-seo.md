# AgriciDaniel/on-page-seo

⭐ 291 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AgriciDaniel/on-page-seo) · [官网](https://agricidaniel.com/blog/free-seo-audit-tools) · 个人维护

**给网站管理员批量审计页面 SEO 的开源分析工具**

On-Page SEO 分析工具，单次最多审计 500 个页面，每页输出 74 项 SEO 指标。页面发现经由 Firecrawl API，SEO 分析数据来自 DataForSEO API，两者均需用户自备 API key。前端为 React 19 + TypeScript + Vite，后端 Node.js + Express + SQLite，通过 git clone 源码并以 npm 运行，提供 CSV/JSON 导出、实时进度 SSE 流与生产部署脚本。README 未描述内嵌 AI 生成能力。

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

- 单次审计最多 500 页，每页 74 项 SEO 指标
- 通过 DataForSEO API 获取页面数据、Firecrawl API 发现页面
- Core Web Vitals（LCP/FID/CLS）追踪与 CSV/JSON 报告导出
- SSE 实时审计进度与 API 端点管理

## 适用场景

- 对自己的网站做整站 on-page SEO 审计
- 批量导出 SEO 检查报告（CSV/JSON）
- 追踪 Core Web Vitals 性能指标

## 场景标签

 · 领域:营销/SEO 工具

## 证据(README 行号)

> L9: A comprehensive on-page SEO analysis tool that helps you audit and optimize your website's SEO performance. Analyze 
> L41: - Firecrawl API for page discovery
> L42: - DataForSEO API for SEO analysis

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/on-page-seo 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 284 --> 291
    line [285, 286, 287, 289, 288, 289, 290, 290]
```

2026-12-04 285 → 2027-01-02 290（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4a69b34d86d0` · [字段定义](../../DATASET.md)*
