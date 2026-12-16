# yuhp/opencode-models-discovery

⭐ 242 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**为 OpenCode 动态发现 OpenAI 兼容提供商模型的插件**

OpenCode 插件：查询提供商的模型列表端点（默认 /v1/models），应用可选过滤器后，把发现的模型自动注入 OpenCode 配置。支持 OpenCode v2（providers + /connect 凭据、宿主存储、刷新与控制台命令）并保留 v1 旧版适配器。提供提供商级开关、端点覆盖、超时、模型过滤、人类可读名称，以及可选的元数据富化（limits、reasoning、tools、attachments 等 14 种格式）。凭据仅内存使用，不写入配置、缓存或日志；默认无外部元数据请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从任意返回 OpenAI 兼容模型列表的提供商动态发现模型并注入 OpenCode
- 14 种元数据富化格式（aiproxy、litellm、ollama、vllm、models.dev 等），opt-in 触发
- v2 提供 /models-discovery-refresh、/models-discovery-console 命令与 agent 工具
- 凭据经 /connect 管理，仅在内存解析，不写入配置、缓存或日志

## 适用场景

- 本地运行 Ollama/LM Studio 等提供商时自动把可用模型注册进 OpenCode
- 多提供商环境下按过滤器挑选要暴露给 OpenCode 的模型
- 为发现的模型补充推理/工具/模组等元数据信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O
> L22: - Works with any provider that returns an OpenAI-compatible model-list response

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 214 --> 243
    line [216, 218, 219, 220, 222, 226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241]
```

2026-11-17 216 → 2026-12-16 241（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ced6734325fb` · [字段定义](../../DATASET.md)*
