# yuhp/opencode-models-discovery

⭐ 254 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**为 OpenCode 动态发现 OpenAI 兼容服务商模型的插件**

OpenCode 插件：查询服务商的 /v1/models 端点，应用可选过滤器后把发现的模型自动注入 OpenCode。支持 OpenCode v2（推荐，提供 /connect 凭据、主机托管缓存、刷新与模型控制台命令）并保留 v1 适配器。可选元数据增强支持多种服务商格式；缓存默认关闭；要求至少一个本地或远程 OpenAI 兼容服务商。项目声明非 OpenCode 官方构建。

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
- 支持 OpenCode v2 与 v1 两套配置路径
- 可选元数据增强，支持 aiproxy/litellm/ollama/vllm 等 17 种格式
- 提供刷新/控制台命令与 agent 工具，凭据不落盘

## 适用场景

- 让 OpenCode 自动列出本地 LLM 服务商的可用模型
- 管理多个 OpenAI 兼容端点的模型清单与过滤
- 为发现的模型补充限额、工具调用等元数据

## 场景标签

 · 领域:LLM 基础设施/工具集成

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 225 --> 256
    line [227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242, 244, 246, 247, 249, 250, 251, 253, 254]
```

2026-12-02 227 → 2027-01-01 254（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3584fb5effa3` · [字段定义](../../DATASET.md)*
