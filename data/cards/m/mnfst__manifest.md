# mnfst/manifest

⭐ 7,749 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mnfst/manifest) · [官网](https://manifest.build) · 组织维护

**面向 agent 与应用的开源 LLM 网关：统一端点路由多提供商**

Manifest 是一个开源 LLM 网关，将用户的 API 密钥、订阅和本地模型接入统一的 OpenAI 兼容端点，按请求路由到合适模型。提供自定义路由（API key/订阅/本地模型/自定义 provider）、成功与错误的完整请求日志、费用追踪与预算上限、按标签拆分支出，以及查询失败时跨模型 fallback。通过 Docker 镜像自托管运行在本机或服务器，支持 Railway/Render/AWS/GCP 等一键部署模板；旧的 npm 自托管路径不再支持，Manifest Cloud 不再接受新账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容端点，"model": "auto" 自动选模型
- 700+ 模型经 34 个内置 provider 连接，另支持自定义端点
- 完整请求日志、费用追踪与按标签预算上限
- 查询失败时跨模型 fallback

## 适用场景

- 为 AI agent 和应用统一接入多个模型提供商
- 追踪并控制团队在 LLM 上的支出与预算
- 自托管管理 API key、订阅与本地模型的混合路由

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, and local mode
> L32: - 🔀 Custom Routing: API keys, Subscriptions, Local models, Custom providers
> L40: Manifest runs on your own machine or server, and ships as a Docker image. One command:

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/manifest 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7736 --> 7742
    line [7737, 7741, 7741]
```

2026-12-31 7,737 → 2027-01-02 7,741（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c332be0845a1` · [字段定义](../../DATASET.md)*
