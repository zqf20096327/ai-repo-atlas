# yuseferi/opencode-litellm

⭐ 121 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yuseferi/opencode-litellm) · [官网](https://www.npmjs.com/package/opencode-plugin-litellm) · 个人维护

**为 OpenCode CLI/Desktop 接入 LiteLLM 代理并自动发现模型的插件**

TypeScript 编写的 OpenCode 插件（npm 包 opencode-plugin-litellm），自动探测运行中的 LiteLLM 代理，查询 /v1/models 拉取全部模型并注册进 OpenCode 的 provider 注册表，免去手动维护 models 配置与重启。提供磁盘缓存（stale-while-revalidate）、模型名格式化、能力标志与 token 限额补充、实际价格映射、SSO/API key 多种认证、健康过滤、/litellm-status 等命令。2.x 仅支持 OpenCode 2，OpenCode 1 需固定 1.x 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测 localhost:4000/:8000/:8080 的 LiteLLM 代理并动态发现模型
- 磁盘缓存 + 后台刷新，缓存 7 天过期，/litellm-refresh 可手动刷新
- 从 /v1/model/info 补充模态、token 限额、能力标志与实际计费价格
- 支持 include/excludeModels glob 将一个代理拆分为多个 provider

## 适用场景

- 让 OpenCode 的模型选择器自动跟随 LiteLLM model_list 变化
- 通过 LiteLLM 代理统一管理团队的多模型接入与预算
- 在 OpenCode 2 中按成本路由子代理任务到低价模型

## 场景标签

 · 领域:LLM 基础设施/接入工具

## 证据(README 行号)

> L5: **OpenCode 2 CLI and Desktop + LiteLLM provider with zero configuration.**
> L19: Auto-detect a running LiteLLM proxy, pull every model from `/v1/models`, and register them in OpenCode.
> L46: `opencode-litellm` removes that loop entirely. It queries your LiteLLM proxy during plugin setup and registers disc

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/opencode-litellm 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-24", "2026-12-27"]
    y-axis "stars" 112 --> 122
    line [113, 114, 115, 116, 117, 118, 119, 120, 121, 121]
```

2026-11-28 113 → 2026-12-27 121（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `68cf1ac7d500` · [字段定义](../../DATASET.md)*
