# yuhp/opencode-models-discovery

⭐ 232 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：自动发现 OpenAI 兼容提供商的模型列表**

一个 OpenCode 插件，向提供商的模型列表端点（默认 /v1/models）发起查询，经可选过滤后将发现的模型注入 OpenCode 配置。区分 OpenCode v2（plugins/providers 配置，主推）与 v1（遗留适配，含 XDG 缓存与 Mimocode 兼容）。提供刷新/浏览命令与 agent 工具、按提供商的作用域配置（端点覆盖、超时、include/exclude 过滤、缓存），并可选启用元数据丰富以补充限制、推理、工具等字段；未启用时插件不访问外部元数据源。要求宿主 OpenCode 支持插件且至少一个 OpenAI 兼容提供商。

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

- 从 /v1/models 或自定义端点动态发现模型并注入 OpenCode
- 提供商级配置：端点覆盖、超时、模型过滤与可选缓存
- 可选元数据丰富，支持 aiproxy/litellm/ollama/vllm 等 13 种格式
- 提供 /models-discovery-refresh、/models-discovery-console 命令与 agent 工具

## 适用场景

- 让 OpenCode 自动读取本地 LM Studio/Ollama/vLLM 等服务的模型列表
- 统一管理多个 OpenAI 兼容提供商的模型接入
- 为发现的模型补充元数据（限制、工具、模态等）

## 场景标签

 · 领域:LLM 基础设施/模型接入

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O
> L22: - Works with any provider that returns an OpenAI-compatible model-list response

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 188 --> 236
    line [199, 192, 208, 211, 213, 216, 218, 219, 220, 222, 226, 227, 229, 230, 232]
```

2026-11-02 199 → 2026-12-05 232（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ab93259700e6` · [字段定义](../../DATASET.md)*
