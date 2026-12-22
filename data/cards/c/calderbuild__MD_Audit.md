# calderbuild/MD_Audit

⭐ 22 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/calderbuild/MD_Audit) · [官网](https://calderbuild.github.io/projects/) · 个人维护 · 中文 README

**Markdown SEO 诊断 agent：规则引擎加 LLM 语义分析**

面向 Markdown 内容的 SEO 诊断工具，规则引擎占 75% 权重（元数据、结构、关键词检查），AI 语义分析占 25% 权重（内容深度、可读性、主题相关性），输出总分、分级与优化建议。提供 Web UI、CLI 与 FastAPI HTTP API，支持单文件与批量分析、历史记录查询；AI 不可用时回退为纯规则模式。后端 Python 3.8+/FastAPI，前端 Vue.js。LLM 通过环境变量配置 API key、模型名与 base URL（默认 gpt-4o）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎评分：规则检查 75% + AI 语义分析 25%
- 四个评分维度：元数据 30%、结构 25%、关键词 20%、AI 语义 25%
- 提供 Web UI、CLI（python -m md_audit.main）与 REST API 三种使用方式
- 支持批量分析与历史记录，AI 不可用时降级为纯规则

## 适用场景

- 发布前对 Markdown 文章做 SEO 与 GEO/AEO 就绪度检查
- 批量审计站点内容并查询历史分析结果
- 通过配置文件定制标题长度、关键词密度等规则阈值

## 场景标签

 · 领域:内容营销/SEO 工具

## 证据(README 行号)

> L21: **MD Audit** is a Python-based SEO diagnostic agent for Markdown content. It combines a rule-based engine (75% weig
> L25: - **Dual-Engine Analysis** - Fast rules + intelligent AI insights

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/MD_Audit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-16 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `40c0826fb125` · [字段定义](../../DATASET.md)*
