# meltartica/dsh-mistral-vibe

⭐ 5 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/meltartica/dsh-mistral-vibe) · [官网](https://www.npmjs.com/package/dsh-mistral-vibe) · 个人维护

**为 DeepSeek Harness 接入 Mistral La Plateforme 的模型提供插件**

一个 dsh 插件，将 Mistral La Plateforme API 作为 DeepSeek Harness 的 provider 路由接入：内置 Vibe 模型目录（取自 models.dev）、按模型公开的 thinking 级别映射到 reasoning_effort、reasoning 以 thinking 块流式返回。支持 API key 或 OIDC 账号登录（PKCE 公共客户端、loopback 回调）两种认证；提供双路由（Vibe/Studio 各自凭证）、额度用量表、提示缓存保活与设置页。零安装时依赖，无构建产物，lib/ 即发布源码。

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

- 双认证：API key 或 Mistral 账号 OIDC 登录（复用官方客户端的 client id 与 PKCE 流程）
- 两条路由各自凭证：Vibe 额度耗尽时一次重试转用 Studio key
- 模型目录逐字段读取 models.dev，含 modality、上下文窗口与 reasoning 级别
- 设置页存储完整模型列表，凭证存于 credential store 而非 YAML

## 适用场景

- 在 DeepSeek Harness 中使用 Mistral 模型及额度计量
- 用 Mistral 账号登录而无需手工管理 API key
- 为自定义网关或本地服务端点拉取模型列表

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Mistral on the La Plateforme API as a DeepSeek Harness provider route: the Vibe model
> L49: Requires DeepSeek Harness with the `dsh` CLI.

## 星数曲线

```mermaid
xychart-beta
    title "meltartica/dsh-mistral-vibe 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-05 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `03bf29e4d999` · [字段定义](../../DATASET.md)*
