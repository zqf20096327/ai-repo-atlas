# angeo-dev/module-llms-txt

⭐ 20 · PHP · MIT · 推送 2026-12-02 · [GitHub](https://github.com/angeo-dev/module-llms-txt) · [官网](https://angeo.dev/modules/llms-txt/) · 组织维护

**让 Magento 2 商店目录可被 AI 爬虫读取的模块**

Magento 2 / Adobe Commerce 扩展，为商店生成符合 llmstxt.org v2 规范的 llms.txt、llms-full.txt、llms.jsonl、agents.md 及按需渲染的商品/分类/CMS 页面 Markdown 镜像，并提供 agentic discovery sitemap。支持多店铺、Page Builder 内容过滤策略、客户组价格、大批量目录的流式生成；可通过 cron（默认每日）、CLI 或后台按钮触发。经 composer 安装，MIT 许可。版本 5.0.0 为安全版本，生成文件移至 var/ 并仅经模块提供。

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

- 生成 llms.txt / llms-full.txt / llms.jsonl 及页面级 .md 镜像，含 v2 link relations
- 支持 cron、CLI（angeo:llms:generate）与后台 Generate Now 三种触发方式
- 多店铺、Page Builder 四种过滤策略、MSI 多库存可用性读取
- 流式写盘、有界内存、原子重命名与 ETag/Cache-Control 响应头

## 适用场景

- 让电商商品目录被 ChatGPT/Claude/Perplexity 等爬虫高效抓取
- 为 AI 购物 agent 输出含价格与库存的结构化 JSONL 数据
- 多语言多店铺站点按店铺分别生成 /de/llms.txt 等文件

## 场景标签

 · 领域:电商/AI 可见性工具

## 证据(README 行号)

> L12: **Answer Engine Optimization (AEO) for Magento 2 / Adobe Commerce.** Generates
> L56: |`https://shop/llms.txt`|Spec-compliant llmstxt.org file (compact markdown)|
> L76: Generation happens via cron (daily by default), CLI, or the admin "Generate

## 星数曲线

```mermaid
xychart-beta
    title "angeo-dev/module-llms-txt 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-14", "2026-12-20"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-21 18 → 2026-12-20 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8f7063302053` · [字段定义](../../DATASET.md)*
