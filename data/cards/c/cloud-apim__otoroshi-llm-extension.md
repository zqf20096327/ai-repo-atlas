# cloud-apim/otoroshi-llm-extension

⭐ 19 · Scala · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/cloud-apim/otoroshi-llm-extension) · [官网](https://cloud-apim.github.io/otoroshi-llm-extension/) · 组织维护

**面向 LLM 接入管理的 API 网关扩展（OpenAI 兼容统一接口）**

一组 Otoroshi 插件与资源，通过 OpenAI 兼容的统一 API 接入、配置、安全控制和管理多个 LLM 提供商。提供负载均衡、故障自动回退、重试、语义缓存、按消费者的 token 配额、API key 密钥库、细粒度授权、提示词防护栏、提示词模板库、可导出的审计事件，并支持多模态（TTS/STT/图像/视频）、embeddings、向量存储、会话持久记忆与 agentic workflows。要求 JDK 17+ 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ LLM 提供商接入，统一 OpenAI 兼容 API
- 负载均衡、故障回退、自动重试与语义缓存
- 细粒度授权、guardrails 与按消费者的 token 配额
- 支持 embeddings、向量存储、持久记忆与 agentic workflows

## 适用场景

- 为多个 LLM 提供商建立统一的网关接入点
- 对企业内 LLM 使用做配额、授权与审计
- 通过 guardrails 防止敏感信息泄露
- 用语义缓存降低重复查询成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Connect, setup, secure and seamlessly manage LLM models using an Universal/OpenAI compatible API**
> L25: Otoroshi LLM Extension is set of Otoroshi plugins and resources to interact with LLMs. To know more about it, go to
> L135: **You have to run it on JDK17+**

## 星数曲线

```mermaid
xychart-beta
    title "cloud-apim/otoroshi-llm-extension 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e1490962efcc` · [字段定义](../../DATASET.md)*
