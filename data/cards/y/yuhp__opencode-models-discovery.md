# yuhp/opencode-models-discovery

⭐ 251 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：自动发现 OpenAI 兼容供应商的模型并注入**

一个 OpenCode 插件，向供应商的模型列表端点（默认 /v1/models）发起查询，应用可选过滤器后把发现的模型注入 OpenCode 配置。支持 OpenCode v2 为主集成路径，另保留 v1 适配器；提供 provider 级开关、端点覆盖、超时、模型过滤、可选元数据增强（支持 aiproxy/litellm/ollama/vllm/models.dev 等格式）、缓存与刷新/控制台命令。要求宿主支持插件且至少存在一个 OpenAI 兼容供应商；非 OpenCode 官方构建。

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
- 支持 v2 /connect 凭证管理，凭证不写入配置、缓存或日志
- 可选元数据增强支持 16 种格式（models.dev、litellm、ollama、vllm 等）
- 提供刷新/控制台命令与 agent 工具（models_discovery_refresh/status）

## 适用场景

- 本地运行多个自托管 LLM 网关时自动同步可用模型列表
- 接入 OpenAI 兼容供应商后免去手写模型配置
- 为 OpenCode 中的模型补全上下文长度、工具调用等元数据

## 场景标签

 · 领域:LLM 基础设施/模型接入

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O
> L135: - OpenCode with plugin support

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0f3c8e5169da` · [字段定义](../../DATASET.md)*
