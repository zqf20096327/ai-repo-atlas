# yuhp/opencode-models-discovery

⭐ 251 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yuhp/opencode-models-discovery) · 个人维护

**OpenCode 插件：从 OpenAI 兼容 provider 自动发现并注入模型**

面向 OpenCode 用户的插件，查询 provider 的模型列表端点（默认 /v1/models），应用可选过滤器后将发现的模型自动注入 OpenCode。支持 provider 级启用、端点覆盖、超时与模型过滤，可选人类友好模型名与元数据富化（限额、推理、工具、结构化输出等）。以 OpenCode v2 为主集成，保留 v1 适配器；凭据经 /connect 内存中解析、不写入配置与日志；缓存默认关闭。安装方式为 npm 包，本地开发需 npm run compile。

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
- 支持 v2 /connect 凭据管理与模型控制台、刷新命令
- 可选元数据富化支持 17 种格式（litellm、ollama、vllm、openrouter 等）
- provider 级过滤（includeBy/excludeBy）与可选缓存

## 适用场景

- 在 OpenCode 中自动接入自托管 OpenAI 兼容 provider 的模型列表
- 管理多个 provider 时统一发现并刷新可用模型
- 为发现的模型补充上下文长度、工具支持等元数据

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L10: > Discover models from OpenAI-compatible providers and add them to OpenCode automatically.
> L12: This plugin queries a provider's model endpoint, applies optional filters, and injects the discovered models into O

## 星数曲线

```mermaid
xychart-beta
    title "yuhp/opencode-models-discovery 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 224 --> 253
    line [226, 227, 229, 230, 232, 233, 234, 238, 237, 238, 241, 242, 244, 246, 247, 249, 250, 251]
```

2026-11-26 226 → 2026-12-25 251（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0c75aec0416b` · [字段定义](../../DATASET.md)*
