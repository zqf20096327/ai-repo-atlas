# yuhp/opencode-models-discovery

⭐ 246 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：自动发现 OpenAI 兼容提供商的模型**

面向 OpenCode 用户的插件：查询提供商的模型列表端点（默认 /v1/models），应用可选过滤器，并将发现的模型注入 OpenCode 配置。支持 OpenCode v2 作为主要集成（providers.settings 配置、/connect 凭据、刷新与控制台命令、agent 工具），保留 v1 适配器用于旧配置。提供可选的元数据富化，需显式配置 modelInfoFormat 才会访问外部元数据源；缓存默认关闭。要求至少一个本地或远程 OpenAI 兼容提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 /v1/models 或自定义端点动态发现模型并注入 OpenCode
- 支持 OpenCode v2 与 v1 两种集成路径
- 可选元数据富化（限制、reasoning、tools、modalities 等字段）
- 提供 /models-discovery-refresh 与 /models-discovery-console 命令及 agent 工具

## 适用场景

- 让 OpenCode 自动接入本地 LLM 服务器（如 LM Studio、Ollama）的模型列表
- 管理多个 OpenAI 兼容提供商的模型发现与过滤
- 为发现的模型补充 limits/tools 等元数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O
> L22: - Works with any provider that returns an OpenAI-compatible model-list response

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 217 --> 246
    line [219, 220, 222, 226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242, 244, 244]
```

2026-11-20 219 → 2026-12-19 244（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `422ea5d2e71b` · [字段定义](../../DATASET.md)*
