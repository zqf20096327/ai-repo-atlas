# omnifaces/omnihai

⭐ 37 · Java · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/omnifaces/omnihai) · [官网](https://omnihai.org) · 组织维护

**统一 API 接入多家 AI 提供商的 Java 工具库**

面向 Java 开发者的统一 AI 接入库：以单一一致的 API 通过直连各提供商 REST 端点的方式调用 OpenAI、Anthropic、Google AI、xAI、Ollama 等十余家服务商。功能覆盖同步/异步/流式聊天、文件附件、带滑动窗口记忆的多轮对话、token 用量与成本计算、预算上限、推理力度调节、结构化输出、联网搜索、文本分析与分类。提供 CDI `@AI` 注入集成，支持 Jakarta EE/MicroProfile、Servlet 容器与纯 Java SE 三种运行环境，最低要求 Java 17。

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

- 单一直连 REST 的统一 API 接入 11 类提供商（含 Ollama 本地与自定义端点）
- CDI `@AI` 注入与多提供商聚合查询模式
- token 用量追踪、按费率成本计算与软预算上限控制
- 结构化输出：由类生成 JSON Schema 并解析回类型化 Java 对象

## 适用场景

- 在 Jakarta EE/MicroProfile 应用中统一调用多家大模型 API
- 切换或聚合多个提供商而不改业务代码
- 对 AI 调用做成本核算与预算上限管控
- 将 AI 返回结果直接映射为类型化 Java record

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
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-25 37 → 2026-12-24 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `234cc1d9377b` · [字段定义](../../DATASET.md)*
