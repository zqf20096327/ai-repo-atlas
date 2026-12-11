# heripo-lab/llm-newsletter-kit-core

⭐ 51 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/heripo-lab/llm-newsletter-kit-core) · 组织维护

**给开发者的 LLM 自动化新闻简报生成框架**

TypeScript ESM 框架，编排新闻简报工作流全流程：爬取 → LLM 分析（标签分类、重要性评分）→ 内容生成 → 保存，各阶段通过依赖注入的 Provider 接口可替换（爬虫、LLM、数据库、日志、邮件）。内置重试、结构化日志、预览邮件发送；持久化、调度与订阅者投递由使用方实现。基于 Vercel AI SDK 与 Zod，需自行安装 AI SDK 兼容的模型适配器。源自韩国文化遗产简报服务 Research Radar，后者作为参考实现与示例仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 爬取→分析→生成→保存全流程编排，各阶段 Provider 可依赖注入替换
- 分析阶段经 LLM 输出三个标签、图像上下文与 1-10 重要性评分（结构化输出）
- 按阶段配置模型与提示词，支持 token 限制、温度与采样参数转发
- HTML 模板渲染管线：Markdown 转换、占位符替换、CSS 内联

## 适用场景

- 为特定领域自动生成并分发 AI 筛选的新闻简报
- 按重要性评分筛选文章，达标才生成一期内容
- 复用参考实现 Research Radar 搭建自己的 AI 内容管线

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: A type‑first, extensible toolkit that automates LLM‑based newsletter creation end‑to‑end. It orchestrates Crawling 
> L76: - The core uses AI SDK 7 and Zod 4. Install an AI SDK-compatible model provider separately; provider adapters are d

## 星数曲线

```mermaid
xychart-beta
    title "heripo-lab/llm-newsletter-kit-core 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-12-11"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-12 50 → 2026-12-11 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `79b3fe16684c` · [字段定义](../../DATASET.md)*
