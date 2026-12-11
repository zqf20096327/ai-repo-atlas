# VladLerkin/job-filter

⭐ 5 · Python · 推送 2026-12-08 · [GitHub](https://github.com/VladLerkin/job-filter) · 个人维护

**给资深工程师的多平台职位抓取与 AI 匹配评分工具**

面向资深软件工程师/后端与 Agentic AI 从业者的求职助手：聚合 LinkedIn、Upwork（Apify Actor API）、Hirify 的职位，经 `agy` CLI 调用 LLM 对职位描述做地理资格分类、技术栈抽取、Agentic AI 关键词识别与薪资/红旗标注，再按用户可定制的 Skills Matrix 加权打 0-100 分。支持 pypdf 解析 PDF 简历生成 Markdown CV 与技能年限统计、ATS 黑名单管理、英/俄双语 Web 仪表盘。要求 Python 3.11+ 并依赖外部 `agy` CLI 做 LLM 处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台抓取：LinkedIn、Upwork、Hirify，按 Remote/EMEA/Worldwide 过滤
- LLM 职位富化：地理资格、技术栈、Agentic AI 分类、薪资与红旗识别
- 基于可定制 Skills Matrix 的加权评分（0-100，含惩罚扣分）
- PDF 简历解析为 Markdown CV，含技能年限与类别映射

## 适用场景

- 自动聚合各平台远程/EMEA 职位并按个人技能栈打分排序
- 上传简历让 AI 生成标准化 CV 与技能经验统计
- 一键拉黑流程繁琐或不可访问的 ATS 投递入口

## 场景标签

`网页抓取` `文档解析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Job Filter** is an intelligent assistant and dashboard designed for senior software engineers, backend specialists
> L10: - 🤖 **LLM Vacancy Enrichment**: Analyzes job descriptions via `agy` CLI (e.g. `gemini-4-hydrogen-low`, `gemini-4-ne
> L28: - **Antigravity CLI (`agy`)**: Used for LLM processing (supports `gemini-4-hydrogen-low`, `gemini-4-neon-low`, `cla

## 星数曲线

```mermaid
xychart-beta
    title "VladLerkin/job-filter 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0a3505108526` · [字段定义](../../DATASET.md)*
