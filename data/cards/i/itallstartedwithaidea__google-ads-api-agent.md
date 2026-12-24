# itallstartedwithaidea/google-ads-api-agent

⭐ 32 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/itallstartedwithaidea/google-ads-api-agent) · [官网](https://itallstartedwithaidea.com/work/buddy-google-ads-agent/) · 个人维护

**给广告运营者的 Google Ads API 管理 Agent，含 28 个工具**

开源 Python 版 Google Ads 管理 Agent，提供 28 个自定义工具、6 个子 Agent，通过 Google Ads API 对广告账户进行读写操作，由 Claude 经 Messages API 编排工具调用。仓库提供三种部署路径：Anthropic API 程序化运行（CLI/Python 调用/FastAPI/Docker）、在 Agent 平台 UI 中手动粘贴提示词与代码、以及托管在 Cloudflare 的商业版本（ahmeego.com，源码不在此仓库，其编排机制申请专利中）。运行需自备 Anthropic API key、Google Ads/OAuth2 凭证及 Cloudinary、SearchAPI.io 等第三方账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个自定义工具与 6 个子 Agent，经 Google Ads API 读写广告账户
- 三种部署路径：Anthropic API、Agent 平台 UI、Cloudflare 托管
- 内置 FastAPI 服务器，提供 /chat、/sessions 等 HTTP 端点，支持 docker compose 部署
- v2.0 安全加固：CORS 限制、速率限制、GAQL 注入防护

## 适用场景

- 通过自然语言查询和管理 Google Ads 广告系列
- 把广告管理能力以 REST API 形式集成进自己的 SaaS 或自动化流程
- 在 Agent 平台的可视化界面中手动配置运行该 Agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: An enterprise-grade, AI-powered Google Ads management system with **28 custom tools**, **6 specialized sub-agents**,
> L63: This is the **programmatic deployment** — no manual UI, no clicking. Everything runs through Claude's Messages API 
> L115: That's it. The agent is running, making real Google Ads API calls through your credentials, with Claude orchestrat

## 星数曲线

```mermaid
xychart-beta
    title "itallstartedwithaidea/google-ads-api-agent 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 34
    line [32, 33, 32, 32]
```

2026-11-25 32 → 2026-12-24 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3f67cca699d0` · [字段定义](../../DATASET.md)*
