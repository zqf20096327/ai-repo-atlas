# heripo-lab/llm-newsletter-kit-core

⭐ 51 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/heripo-lab/llm-newsletter-kit-core) · 组织维护

**给开发者的 LLM 通讯自动化框架：抓取→分析→生成全流程**

TypeScript/ESM 的 type-first 工具包，编排爬取、LLM 分析、内容生成、保存四个阶段，各阶段通过支持依赖注入的 Provider 接口替换（爬虫/LLM/数据库/邮件/日志）。内置重试、结构化日志、爬取部分失败处理与预览邮件；持久化、调度与订阅者投递由使用方应用提供。源自韩国文化遗产通讯服务 Research Radar（参考实现），核心包经 npm 分发，需 Node.js 特定版本，模型提供方需另行安装 AI SDK 适配器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Crawling→Analysis→Generation→Save 四阶段可编排，各阶段 Provider 可替换
- 每阶段可配置独立模型与提示词，支持结构化输出分析（标签、图片上下文、1–10 重要性评分）
- 内置重试、链式选项、预览邮件、爬取部分失败处理
- 发布条件判定：候选数量或重要性分数阈值触发生成

## 适用场景

- 自动生成领域专家通讯，按重要性评分筛选候选文章
- 为学术/行业趋势追踪搭建 AI 驱动的内容流水线
- 在不被供应商锁定的情况下替换爬虫、LLM、数据库与邮件组件

## 场景标签

`网页抓取` `工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L19: A type‑first, extensible toolkit that automates LLM‑based newsletter creation end‑to‑end. It orchestrates Crawling 
> L44: - **Core (This Repository):** A domain-agnostic, type-safe engine. It orchestrates the full lifecycle (Crawling → A
> L76: - The core uses AI SDK 7 and Zod 4. Install an AI SDK-compatible model provider separately; provider adapters are d

## 星数曲线

```mermaid
xychart-beta
    title "heripo-lab/llm-newsletter-kit-core 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-22 51 → 2026-12-21 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `619e2452bf88` · [字段定义](../../DATASET.md)*
