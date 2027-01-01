# pushery/sovereign-ai-for-laravel

⭐ 3 · PHP · MIT · 推送 2026-12-30 · [GitHub](https://github.com/pushery/sovereign-ai-for-laravel) · [官网](https://docs.pushery.com/sovereign-ai-for-laravel/) · 组织维护

**为 Laravel AI SDK 接入欧盟端点云模型提供商的包**

面向 Laravel 开发者的 AI SDK provider 扩展包：将 IONOS AI Model Hub、OVHcloud AI Endpoints、Melious、Hetzner Inference API 注册为 Laravel AI SDK 的提供商，请求仅发往欧盟（德国/芬兰等）端点，非白名单 URL 会阻止启动。内置模型目录与能力校验，按模型拒绝不支持的 JSON schema、工具、图像或嵌入请求，并输出 token 用量；Google 云可作为第五个可配置提供商。通过 Composer 安装，无需数据库。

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

- 注册四个 EU 端点云提供商并锁定非 EU URL
- 模型目录能力校验：不支持的请求发送前被拒绝
- token 用量统计与模型目录配置
- Google 作为可选第五提供商，支持图像生成

## 适用场景

- 在 Laravel 应用中以合规 EU 端点调用 LLM
- 按模型能力目录拦截不支持的请求类型
- 跟踪每次请求的输入/输出 token 用量

## 场景标签

 · 领域:LLM 基础设施/SDK 集成

## 证据(README 行号)

> L18: IONOS AI Model Hub, OVHcloud AI Endpoints, Melious and the Hetzner Inference API as providers for the Laravel AI SD
> L71: The package registers four providers of the Laravel AI SDK, `ionos` (IONOS AI Model Hub),

## 星数曲线

```mermaid
xychart-beta
    title "pushery/sovereign-ai-for-laravel 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `196cf1e1cdb4` · [字段定义](../../DATASET.md)*
