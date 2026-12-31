# heripo-lab/llm-newsletter-kit-core

⭐ 51 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/heripo-lab/llm-newsletter-kit-core) · 组织维护

**面向开发者的 LLM 新闻邮件自动化框架**

TypeScript/ESM 框架，编排「爬取→分析→内容生成→保存」的 newsletter 全流程，各阶段通过支持依赖注入的 Provider 接口替换（爬虫、LLM、数据库、邮件、日志）。内置重试、结构化日志、部分爬取失败处理与预览邮件；持久化、调度与订阅者投递由使用方应用提供。源自韩国文化遗产 newsletter 服务 Research Radar，后者作为参考实现单独开源。使用方需自行安装 AI SDK 兼容的模型 provider。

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

- Crawling→Analysis→ContentGeneration→Save 全流程 DI Provider 可替换
- 每阶段可配置独立模型与 prompt（promptProvider）
- 内置重试、链式选项、预览邮件与结构化日志
- 提供 Research Radar 参考实现与线上示例

## 适用场景

- 为特定领域（如学术、考古）自动生成并定时发送研究简报
- 基于自有数据源构建 AI 内容分析管线
- 以代码方式控制各阶段模型选择与输出配置

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L19: A type‑first, extensible toolkit that automates LLM‑based newsletter creation end‑to‑end. It orchestrates Crawling 
> L44: - **Core (This Repository):** A domain-agnostic, type-safe engine. It orchestrates the full lifecycle (Crawling → A
> L76: - The core uses AI SDK 7 and Zod 4. Install an AI SDK-compatible model provider separately; provider adapters are d

## 星数曲线

```mermaid
xychart-beta
    title "heripo-lab/llm-newsletter-kit-core 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-02 51 → 2026-12-31 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d052505447b9` · [字段定义](../../DATASET.md)*
