# yuseferi/opencode-litellm

⭐ 120 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuseferi/opencode-litellm) · [官网](https://www.npmjs.com/package/opencode-plugin-litellm) · 个人维护

**为 OpenCode 用户自动接入 LiteLLM 代理并动态发现模型的插件**

TypeScript 编写的 OpenCode 插件（npm 包 opencode-plugin-litellm），自动探测运行中的 LiteLLM 代理（默认探测 localhost 的 4000/8000/8080 端口），从 /v1/models 拉取模型列表并注册进 OpenCode 的 provider 注册表，免去手写 models 配置。支持 OpenCode V1（1.18.29+）与 V2（2.0.19+）两种入口，提供磁盘缓存与后台刷新（缓存 7 天过期）、模型名格式化、模态过滤、真实计费映射、推理力度变体、Responses API 路由、SSO 登录及 includeModels/excludeModels 目录拆分等配置项。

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

- 自动探测本地 LiteLLM 代理并从 /v1/models 动态发现模型
- 磁盘缓存 stale-while-revalidate 机制，缓存 7 天过期
- 支持推理力度变体展示与 Responses API 自动路由
- includeModels/excludeModels glob 模式拆分模型目录

## 适用场景

- 让 OpenCode 模型选择器自动跟随 LiteLLM 代理的 model_list 变化
- 团队通过 LiteLLM 统一网关时免去逐个维护模型配置
- 需要展示代理真实计费与模型能力标志的接入场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: Auto-detect a running LiteLLM proxy, pull every model from `/v1/models`, and register them in OpenCode.
> L40: `opencode-litellm` removes that loop entirely. It queries your LiteLLM proxy during plugin setup and registers disc
> L85: |🔌 **OpenCode V1 + V2**|Supports OpenCode 2's native `Plugin.define`, provider transforms, event subscription, and 

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/opencode-litellm 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 110 --> 121
    line [111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 120]
```

2026-11-20 111 → 2026-12-19 120（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `336255b91ef5` · [字段定义](../../DATASET.md)*
