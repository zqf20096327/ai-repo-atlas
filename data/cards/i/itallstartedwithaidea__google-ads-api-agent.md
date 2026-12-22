# itallstartedwithaidea/google-ads-api-agent

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/itallstartedwithaidea/google-ads-api-agent) · [官网](https://itallstartedwithaidea.com/work/buddy-google-ads-agent/) · 个人维护 · 中文 README

**基于 Claude 的 Google Ads 管理代理，含 28 个工具与 6 个子代理**

开源 Python 代理，通过 Anthropic Messages API 与工具调用对 Google Ads 账户进行读写管理：提供 28 个自定义工具、6 个子代理，覆盖广告系列查询、创意生成等操作。部署方式有三种：Anthropic API 编程式运行（CLI/Python 调用/FastAPI/Docker）、代理平台 UI 粘贴部署、Cloudflare 托管生产版（托管部分闭源、专利待定，仅开源本仓库代码）。需要 Anthropic API key、Google Ads API 凭证及多个第三方服务账号。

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

- 28 个自定义工具与 6 个子代理，经 Google Ads API 读写账户
- 支持 CLI 交互、Python 嵌入与 FastAPI REST 接口三种运行方式
- 提供 docker compose 部署与会话管理端点
- v2.0 加固安全：CORS、限流、GAQL 注入防护

## 适用场景

- 用自然语言查询和管理多个 Google Ads 广告系列
- 将广告管理代理嵌入自有 SaaS 或自动化流水线
- 通过 REST API 为前端提供广告账户对话入口

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: An enterprise-grade, AI-powered Google Ads management system with **28 custom tools**, **6 specialized sub-agents**,
> L42: |**A: Anthropic API (Programmatic)**|Production apps, SaaS, automation pipelines|Anthropic API key + Python|

## 星数曲线

```mermaid
xychart-beta
    title "itallstartedwithaidea/google-ads-api-agent 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-22"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b10af14cbc6f` · [字段定义](../../DATASET.md)*
