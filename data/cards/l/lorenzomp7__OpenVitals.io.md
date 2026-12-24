# lorenzomp7/OpenVitals.io

⭐ 5 · TypeScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/lorenzomp7/OpenVitals.io) · [官网](https://openvitals.io) · 个人维护

**个人健康数据自托管平台：AI 导入化验单并追踪指标**

自托管的健康记录平台：上传化验 PDF、CSV、图片或 Apple Health 导出，AI 解析并归一化数值、单位与标准编码，支持跨年趋势追踪，每个数据点带来源溯源、置信度评分与审计记录。可同步 Whoop 数据、记录用药并与指标做相关性分析、生成限时分类共享链接供医生查看、基于自身记录的带引用 AI 问答。技术栈为 Next.js/TypeScript/PostgreSQL，提供 openvitals.io 托管版，亦可按 README 部署到自有服务器；AI 功能依赖 Anthropic Claude API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 解析化验 PDF/CSV/图片并映射标准编码，带溯源与置信度
- Whoop 同步与 Apple Health XML 导入
- 带引用、基于本人记录的健康问答
- 插件 SDK 支持自定义解析器、视图与分析器

## 适用场景

- 把多年散落的化验报告汇总成可追踪的趋势曲线
- 给不同科室医生生成只含相关指标的分限时共享链接
- 记录用药并观察其对 biomarker 的影响
- 向 AI 提问并获得基于自身记录与日期引用的回答

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: OpenVitals parses, normalizes, and tracks health records from any lab, provider, or format. Upload a PDF from Quest
> L21: - **AI Health Chat** — Ask questions about your health data and get answers grounded in your actual records, with c


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `984d763a7ae9` · [字段定义](../../DATASET.md)*
