# AuuCoder/gptGrok2api

⭐ 310 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AuuCoder/gptGrok2api) · [官网](https://muyuai.top) · 个人维护 · 中文 README

**自托管 GPT/Grok 账号池网关，转换为 OpenAI 兼容 API**

自托管的 GPT 与 Grok 统一网关，将订阅账号能力转换为 OpenAI 兼容 API，提供 Chat Completions、Responses、Images 与 Anthropic Messages 兼容入口。核心机制包括账号池与调度、后台探测与自动恢复（退避重试）、内置注册中心（临时邮箱/iCloud 隐私邮箱/接码）、本地 Captcha Solver 处理 Turnstile、代理轮换与 WARP 稳定出口，并附带 Vue3 管理控制台。面向需要自托管管理 GPT/Grok 账号并对外提供 API 的用户；部署依赖 Docker Compose，至少 2 GB 内存，需可访问上游服务的网络出口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 网关：按模型自动分流 GPT 与 Grok，提供 /v1 与 /grok/v1 入口
- 内置注册中心：整合临时邮箱、Outlook Token、iCloud Privacy Mail 与本地 Captcha Solver
- 账号生命周期管理：导入、分组、额度同步、探测与自动恢复、代理绑定
- 支持 Docker Compose、WARP 编排与 JSON/SQLite/PostgreSQL/Git 存储后端

## 适用场景

- 将已有的 GPT/Grok 订阅账号聚合成 OpenAI 兼容 API 供应用调用
- 批量注册并维护 GPT/Grok 账号池，自动探测失效并恢复
- 通过代理与 WARP 编排管理跨地区网络出口
- 用控制台统一管理账号、邮箱、日志与图片生成记录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: GPTGrok2API 是一个自托管的 GPT 与 Grok 统一网关，将已接入的订阅账号能力转换为 OpenAI 兼容 API，并提供账号、代理、注册、日志、图片和运行状态管理控制台。
> L16: |统一 API 网关|合并 GPT、Grok SSO 与 Grok Build OAuth 模型目录；根 `/v1` 根据模型自动分流，同时保留 `/grok/v1` 完整 Grok 接口。|

## 星数曲线

```mermaid
xychart-beta
    title "AuuCoder/gptGrok2api 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 291 --> 311
    line [293, 292, 293, 294, 298, 300, 301, 302, 303, 305, 308, 309, 310, 310]
```

2026-11-23 293 → 2026-12-22 310（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2c6c96f69f08` · [字段定义](../../DATASET.md)*
