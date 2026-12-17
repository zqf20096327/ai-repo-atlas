# yuhp/opencode-models-discovery

⭐ 242 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：自动发现 OpenAI 兼容提供商的模型并注入**

面向 OpenCode 用户的插件，从 OpenAI 兼容提供商的模型列表端点（默认 /v1/models）动态查询模型，经可选过滤后自动注入 OpenCode 配置。支持 v2 与 v1 两代配置适配、提供商级开关/端点覆盖/超时/模型过滤、人性化模型名与可选的元数据增强（限速、工具调用、模态等），并提供刷新命令、缓存与模型控制台。需 OpenCode 插件支持和至少一个本地或远程 OpenAI 兼容提供商。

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
- 提供商级启用、端点覆盖、超时与模型过滤
- 可选元数据增强，支持 14 种格式（litellm/ollama/vllm 等）
- v2 提供 /connect 凭据管理、刷新命令与模型控制台

## 适用场景

- 让 OpenCode 自动接入本地 Ollama/LM Studio 等提供商的全部模型
- 统一管理多个 OpenAI 兼容网关的模型清单
- 为发现的模型补充限制、工具调用等元数据

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 214 --> 244
    line [216, 218, 219, 220, 222, 226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242]
```

2026-11-18 216 → 2026-12-17 242（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b121cc6c09a5` · [字段定义](../../DATASET.md)*
