# yuseferi/opencode-litellm

⭐ 121 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yuseferi/opencode-litellm) · [官网](https://www.npmjs.com/package/opencode-plugin-litellm) · 个人维护

**OpenCode CLI/桌面版插件：自动发现 LiteLLM 代理上的模型并注册**

面向 OpenCode（CLI v1/v2 与 Desktop）用户的 LiteLLM 提供方插件：启动时探测本地常见端口的 LiteLLM 代理，读取 /v1/models 与 /v1/model/info，将发现的模型注册进 OpenCode 的 provider registry，无需手工维护 models 配置块。机制包括磁盘缓存（stale-while-revalidate、7 天过期）、按 model_info 过滤嵌入/图像/音频模型、映射真实计费字段、推理强度变体展开、/v1/responses 路由、SSO/凭据管理与 glob 模式的模型目录拆分。支持 OpenCode 2 的 Plugin.define 与 1.18.29+ 的 legacy server() 入口。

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

- 自动探测 LiteLLM 代理并从 /v1/models 动态发现注册模型
- stale-while-revalidate 磁盘缓存，条目 7 天过期
- 映射 token 单价与缓存读写成本到 OpenCode cost 字段
- 支持 /v1/responses 路由、推理强度变体与 LiteLLM SSO/OpenID Connect 登录

## 适用场景

- 统一通过 LiteLLM 代理接入多个上游模型而免维护模型清单
- 代理端新增模型后 OpenCode 选择器自动同步
- 按命名前缀将一个代理目录拆成多个 OpenCode provider
- 团队经网关（如 Cloudflare Access）访问模型并配置自定义请求头

## 场景标签

 · 领域:LLM 基础设施/开发工具插件

## 证据(README 行号)

> L19: Auto-detect a running LiteLLM proxy, pull every model from `/v1/models`, and register them in OpenCode.
> L40: `opencode-litellm` removes that loop entirely. It queries your LiteLLM proxy during plugin setup and registers disc
> L85: |🔌 **OpenCode V1 + V2**|Supports OpenCode 2's native `Plugin.define`, provider transforms, event subscription, and 

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/opencode-litellm 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 111 --> 122
    line [112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 121]
```

2026-11-26 112 → 2026-12-25 121（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b52c4bdec78f` · [字段定义](../../DATASET.md)*
