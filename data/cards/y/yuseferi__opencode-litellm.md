# yuseferi/opencode-litellm

⭐ 120 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuseferi/opencode-litellm) · [官网](https://www.npmjs.com/package/opencode-plugin-litellm) · 个人维护

**OpenCode CLI/桌面端插件：自动发现并注册 LiteLLM 代理模型**

一个面向 OpenCode CLI（v1 与 v2）及 Desktop 的 TypeScript 插件，将 LiteLLM 代理接入为 provider。插件启动时探测本地常见端口上的 LiteLLM 代理，查询 /v1/models 动态拉取全部模型并注册进 OpenCode 的 provider 注册表，免去手工维护 models 配置与重启；支持磁盘缓存与后台刷新、模型名称格式化、模态过滤、成本映射、推理力度变体、Responses-API 路由、SSO/API key 认证及模型目录的 glob 过滤。仅覆盖 OpenCode 1.18.29+/2.x。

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

- 自动探测运行中的 LiteLLM 代理并从 /v1/models 动态发现模型
- stale-while-revalidate 磁盘缓存，7 天过期，新会话后台刷新
- 映射 /v1/model/info 的成本、模态与能力标志，隐藏 embedding/图像/音频模型
- 支持推理力度变体、Responses-API 路由与 LiteLLM SSO/OpenID Connect 登录

## 适用场景

- 通过 LiteLLM 统一代理多个模型并在 OpenCode 中直接选用
- 代理端 model_list 更新后无需手改 OpenCode 配置
- 为团队网关配置 SSO/API key 与自定义请求头

## 场景标签

 · 领域:LLM 基础设施/接入工具

## 证据(README 行号)

> L5: **OpenCode CLI (v1 and v2) and Desktop + LiteLLM provider with zero configuration.**
> L19: Auto-detect a running LiteLLM proxy, pull every model from `/v1/models`, and register them in OpenCode.
> L40: `opencode-litellm` removes that loop entirely. It queries your LiteLLM proxy during plugin setup and registers disc

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/opencode-litellm 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 109 --> 121
    line [110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 120]
```

2026-11-17 110 → 2026-12-16 120（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `db3f5a06ec7b` · [字段定义](../../DATASET.md)*
