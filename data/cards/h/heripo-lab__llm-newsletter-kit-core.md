# heripo-lab/llm-newsletter-kit-core

⭐ 51 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/heripo-lab/llm-newsletter-kit-core) · 组织维护

**给开发者的 LLM 新闻邮件自动化编排框架**

源自韩国文化遗产通讯服务 Research Radar 的 TypeScript 框架，编排 Crawling → Analysis → Content Generation → Save 四阶段流水线，各阶段通过可依赖注入的 Provider 接口替换（爬虫/LLM/数据库/邮件/日志）。内置重试、结构化日志、部分爬取失败处理与预览邮件；持久化、调度与订阅者投递由使用方应用实现。以 ESM-only npm 包发布，需 Node.js 特定版本范围，模型接入需另装 AI SDK 兼容 provider。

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

- 四个阶段的 DI Provider 接口均可替换，无厂商锁定
- 每阶段可配置独立模型与 prompt，输出 token 上限与重试可调
- 内置重试、结构化日志与预览邮件等运维功能
- 附带 Research Radar 参考实现与真实生成样例

## 适用场景

- 为特定领域自动生成周期性研究动态邮件
- 在代码层自定义爬取、评分与生成逻辑，避免 no-code 限制
- 复用参考实现搭建自己的 AI 内容流水线

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: A type‑first, extensible toolkit that automates LLM‑based newsletter creation end‑to‑end. It orchestrates Crawling 
> L76: - The core uses AI SDK 7 and Zod 4. Install an AI SDK-compatible model provider separately; provider adapters are d

## 星数曲线

```mermaid
xychart-beta
    title "heripo-lab/llm-newsletter-kit-core 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-25 51 → 2026-12-24 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a23f40d7a93d` · [字段定义](../../DATASET.md)*
