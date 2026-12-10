# omnifaces/omnihai

⭐ 37 · Java · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/omnifaces/omnihai) · [官网](https://omnihai.org) · 组织维护

**Java 开发者的多 AI 供应商统一 API 工具库**

面向 Java 生态的 AI 工具库：通过直接调用各家供应商的 REST API，为多个 AI 供应商提供单一一致的 API，提供一等 Jakarta EE 与 MicroProfile 集成。硬性要求仅 Java 17 与 JSON-P 实现，CDI/EL/MP Config 为可选，仅 @AI 注入功能需要。功能覆盖同步/异步/流式聊天、文件附件、带滑动窗口记忆的多轮对话、token 用量与成本计算及预算上限、推理力度调节、结构化输出、Web 搜索、文本分析与分类。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过统一 API 接入 10 家供应商，直接调用其 REST API 端点
- @AI 注入 + CDI 集成，支持 Java SE 经 Weld SE 运行
- token 用量追踪、按百万 token 计价与软性预算上限
- 结构化输出：从类生成 JSON schema 并解析回类型化对象

## 适用场景

- 在 Jakarta EE / MicroProfile 应用中接入多个 AI 供应商
- 用 @AI 注入方式在 CDI bean 中声明式使用聊天服务
- 对多个供应商的回答做聚合以交叉验证或汇总
- 对 AI 调用做成本核算与预算控制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A unified Java AI utility library, with first-class Jakarta EE and MicroProfile integration.
> L14: OmniHai provides a single, consistent API to interact with multiple AI providers. It achieves that by interacting w
> L101: ## Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "omnifaces/omnihai 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-11 37 → 2026-12-10 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e8e1eb83b24b` · [字段定义](../../DATASET.md)*
