# sipyourdrink-ltd/hireex

⭐ 10 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/sipyourdrink-ltd/hireex) · [官网](https://hireex.ai) · 组织维护

**求职者本地工作区：收集职位、与简历比对、跟踪申请**

面向求职者的本地工作区应用：收集各招聘源职位、按个人档案生成匹配评分与缺失条件提示、管理申请状态与备注。数据存储在本地安装中，AI 为可选配置：可选本地 Ollama、自有 API key（OpenRouter/Hugging Face/Cloudflare/OpenAI 兼容端点）、Apple Foundation Models 或完全关闭 AI。通过 Docker Compose 部署，默认绑定 127.0.0.1，无登录。许可为自定义的 Job Seeker License 1.0，source-available，对求职者免费但非开源。技术栈为 FastAPI、PostgreSQL 17/pgvector、Redis、Next.js 静态导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 职位收集、匹配评分与申请状态跟踪一体化，AI 可关闭
- 模型可自选：本地 Ollama、Apple Foundation Models、OpenRouter、Hugging Face、Cloudflare Workers AI 或 OpenAI/Anthropic 兼容端点
- 内置职位源注册表：Greenhouse、Lever、Ashby、RemoteOK 等，LinkedIn 不含抓取器
- 本地 MCP 服务器支持 Claude 插件协助配置与职位复审

## 适用场景

- 把各雇主招聘板的职位集中到一处并标注匹配度
- 跟踪从保存、投递到面试、offer 的申请进度
- 在本地模型上做职位与简历的匹配评分，不出云

## 场景标签

 · 领域:求职/效率工具

## 证据(README 行号)

> L5: **A local workspace for your job search.**
> L8: You choose the AI model, or leave AI off. Your installation holds your data.
> L146: |AI off|No provider account; model-based extraction and matching stay off|

## 星数曲线

```mermaid
xychart-beta
    title "sipyourdrink-ltd/hireex 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 7, 10, 10]
```

2026-12-19 3 → 2026-12-28 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `09779a89e19c` · [字段定义](../../DATASET.md)*
