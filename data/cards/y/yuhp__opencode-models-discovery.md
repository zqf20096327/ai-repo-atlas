# yuhp/opencode-models-discovery

⭐ 250 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：从 OpenAI 兼容 provider 动态发现模型并注入**

一个 OpenCode 插件，查询 provider 的模型列表端点（默认 /v1/models），应用可选过滤器后把发现的模型注入 OpenCode 配置。支持 v2 的 /connect 凭据管理、宿主存储、刷新命令与模型控制台，并保留 v1 旧版适配器；提供 provider 级开关、端点覆盖、超时与模型过滤，可选从 15 种格式（含 ollama、vllm、openrouter、litellm 等）做元数据增强。以 npm 包分发，需 OpenCode 插件支持及至少一个 OpenAI 兼容 provider。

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
- provider 级启用、端点覆盖、超时与模型过滤配置
- 可选元数据增强支持 15 种格式（aiproxy、litellm、ollama、vllm 等）
- 同时提供 OpenCode v2 主线集成与 v1 旧版适配

## 适用场景

- 让 OpenCode 自动发现自托管 LLM 网关上的可用模型
- 本地 LLM 环境（LM Studio、Ollama 等）批量接入 OpenCode
- 为发现的模型补充限额、推理、工具调用等元数据

## 场景标签

 · 领域:LLM 基础设施/接入工具

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 220 --> 252
    line [222, 226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242, 244, 246, 247, 249, 250]
```

2026-11-25 222 → 2026-12-24 250（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6f858dd379e0` · [字段定义](../../DATASET.md)*
