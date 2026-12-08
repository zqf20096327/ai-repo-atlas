# samthaka/matchcv

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/samthaka/matchcv) · 个人维护

**面向求职者的简历构建与职位描述匹配平台**

npm workspaces 单仓项目，含 React 前端与 Express API。提供邮箱注册登录（JWT、速率限制）、简历文件解析（PDF/DOCX，Gemini 生成结构化草稿）、ATS 检查、模板管理与可选文本 PDF 导出。职位匹配流程由 Groq 做首轮需求抽取与加权覆盖评分，低置信时转交 Gemini 生成关键词缺口与要点改写建议，并生成含重算分数的定制简历预览。需本地 MongoDB、Gemini/Groq API key；暂无 Redis 缓存与分析功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Groq 首轮评分 + Gemini 二阶段建议的双模型匹配流程
- 解析 PDF/DOCX 简历并由 Gemini 生成结构化草稿，文件不落盘
- 内置 O*NET 派生技术技能分类及幂等同步脚本
- 支持定制模板与可选文本 PDF 导出

## 适用场景

- 生成 ATS 友好格式的简历 PDF
- 将简历与职位描述比对，找出缺失关键词
- 基于 AI 改写要点生成针对岗位的定制简历版本

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: MatchCV is an AI-powered resume matching and analytics platform. This repository
> L118: saved `resumeId` and raw `jobDescriptionText`. Groq performs the first pass:
> L44: Resume parsing also requires a Google AI Studio Gemini API key in

## 星数曲线

```mermaid
xychart-beta
    title "samthaka/matchcv 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-05 15 → 2026-12-08 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0e95c724cf94` · [字段定义](../../DATASET.md)*
