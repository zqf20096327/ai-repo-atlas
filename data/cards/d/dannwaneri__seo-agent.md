# dannwaneri/seo-agent

⭐ 61 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dannwaneri/seo-agent) · 个人维护

**面向站长/SEO 从业者的本地 SEO 审计 agent**

基于 Python、Browser Use 与 Claude API 的本地 SEO 审计工具：在可见的 Chromium 浏览器窗口中访问真实页面，提取 SEO 信号、异步检查失效链接、为反链域名评分、解析 Search Console 导出寻找 quick wins、映射内链主题簇，并将结果增量写入 JSON 报告，支持中断后恢复。另含独立模块：SERP 特征检测与跨 Claude/ChatGPT/Gemini/Perplexity/Bing Copilot 五个引擎的域名引用可见性检查（经 SearchApi）。需 Anthropic 与 SearchApi 的 API key；agent-audit 由 Claude 在最多 8 轮受限循环中调用页面检查工具完成，页面真实值由代码测量而非模型计数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实 Chromium 浏览器访问页面并提取 SEO 信号，报告可中断续跑
- 反链按主题相关性/流量质量/垃圾分三轴加权评分并分档
- SERP 特征检测覆盖 AI Overview、精选摘要、PAA 等 7 类
- 跨 5 个引擎的域名引用可见性检查与引用矩阵输出

## 适用场景

- 审计自己网站的标题冲突、孤岛页、缺失内链等 SEO 问题
- 评估外链域名列表是否值得争取
- 检查目标查询下各 AI 引擎是否引用自己的域名
- 从 Search Console 导出中定位可优化查询与 cannibalisation

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A local SEO co-pilot built with Python, Browser Use, and the Claude API. Visits real pages in a visible browser wind
> L44: - `serp-features` — query SearchApi for each target query and detect which SERP features are present (AI Overview, 

## 星数曲线

```mermaid
xychart-beta
    title "dannwaneri/seo-agent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-02 60 → 2026-12-31 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9422f556d75c` · [字段定义](../../DATASET.md)*
