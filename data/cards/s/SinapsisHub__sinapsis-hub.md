# SinapsisHub/sinapsis-hub

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/SinapsisHub/sinapsis-hub) · [官网](https://sinapsis.tech/) · 组织维护

**用统一契约组合模型/框架/API 的 AI 系统构建框架**

Sinapsis 是一个 AI 系统组合框架：把模型、库、API 与自定义 Python 代码封装为可复用的 Template，再组合成 Agent，通过统一接口与共享数据模型互联，各组件可保持各自的依赖栈与执行环境。以 100+ 独立包构成 monorepo 生态，按需安装（如 sinapsis-doctr、sinapsis-openai），提供 CLI、Python、API、VS Code 等访问方式，UI 尚未发布，Cloud 托管平台提供隔离环境、分布式执行与部署能力。面向构建生产级 AI 系统的开发者。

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

- Template/Agent 模型：组件组合、统一契约、计算与执行分离
- 100+ 独立包生态，按需安装，各包独立依赖与版本
- 同一 Agent 模型可通过 Python/CLI/UI/VS Code/API 访问
- Sinapsis Cloud 提供隔离环境、分布式执行与托管部署

## 适用场景

- 组合 OCR、目标检测等 CV 模型与数据处理构建流水线
- 组合 OpenAI/Anthropic 等模型与自定义逻辑构建 agent 工作流
- 在本地开发后将 Agent 分布式部署到自有基础设施或云

## 场景标签

`Agent 框架` `OCR` `目标检测` · 领域:Agent 开发

## 证据(README 行号)

> L10: A single contract for the AI ecosystem.
> L14: Compose and build AI systems from reusable components. Combine models, frameworks, APIs, data, and custom code thro
> L160: - AI agents and workflows — Compose models, APIs and custom Python logic into real-time or event-driven applicatio
> L197: **No forced model provider. No single required runtime.**

## 星数曲线

```mermaid
xychart-beta
    title "SinapsisHub/sinapsis-hub 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 39 --> 83
    line [42, 53, 54, 55, 56, 57, 58, 62, 66, 69, 79, 80]
```

2026-11-18 42 → 2026-12-17 80（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9d23ef2025d4` · [字段定义](../../DATASET.md)*
