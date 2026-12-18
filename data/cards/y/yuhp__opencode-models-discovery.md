# yuhp/opencode-models-discovery

⭐ 244 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：自动发现 OpenAI 兼容提供商的模型并注入**

面向 OpenCode 用户的插件，通过查询提供商的模型列表端点（默认 /v1/models）动态发现模型，应用过滤规则后注入 OpenCode 配置。支持 OpenCode v2 为主集成路径，保留 v1 旧版适配器；提供刷新与浏览命令、可选的元数据丰富（支持 15 种格式）、凭据通过 /connect 原生管理且不落盘。以 npm 包分发，本地开发需编译。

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
- 提供商级启用、端点覆盖、超时与模型过滤配置
- 可选元数据丰富，支持 15 种格式（models.dev、litellm、ollama、vllm 等）
- v2 /connect 凭据内存使用，不写入配置、缓存或日志

## 适用场景

- 让 OpenCode 自动接入自托管 LLM 提供商的模型列表
- 统一管理多个 OpenAI 兼容端点的模型发现与过滤
- 为发现的模型补充上下文长度、工具支持等元数据

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O
> L22: - Works with any provider that returns an OpenAI-compatible model-list response

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 216 --> 246
    line [218, 219, 220, 222, 226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242, 244]
```

2026-11-19 218 → 2026-12-18 244（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81e3e74e4acb` · [字段定义](../../DATASET.md)*
