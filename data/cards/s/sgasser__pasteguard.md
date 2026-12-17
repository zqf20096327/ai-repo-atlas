# sgasser/pasteguard

⭐ 863 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sgasser/pasteguard) · [官网](https://pasteguard.com) · 个人维护

**本地优先隐私代理：发送给 AI 前掩码 PII 与密钥**

PasteGuard 是部署在应用与 AI 提供商之间的本地代理，在请求离开本机前将姓名、邮箱、电话、信用卡号、API 密钥等 PII 与敏感值替换为占位符，并在响应中将支持的占位符还原，原始数据保留在本地。覆盖三个入口：浏览器聊天（实验性扩展）、应用与 API（改一个 base URL 即可接入）、编码代理（Codex/Claude Code 等）。提供 Mask 与 Route 两种模式，Route 模式可将含敏感数据的请求转给本地 LLM。仪表盘默认关闭，需在 config.yaml 中开启。以 Docker 镜像分发，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种接入位置：浏览器聊天、应用 API、编码代理
- Mask 模式实时掩码 PII 与密钥，含流式响应
- Route 模式将含敏感数据的请求路由到 Ollama/vLLM/llama.cpp 等本地 LLM
- OpenTelemetry 遥测属性同样掩码；仪表盘记录每次请求的掩码详情

## 适用场景

- 团队需把客户记录或日志交给云 AI 但不能发送原始数据
- 应用改一个 base URL 即对发往提供商的请求做掩码
- 敏感请求走本地模型、普通请求走云提供商的分流
- 编码代理的日志、堆栈、配置出机前清理密钥

## 场景标签

 · 领域:AI 基础设施/隐私代理

## 证据(README 行号)

> L36: **Apps, SDKs, and internal AI products.** Point your application to PasteGuard instead of the provider directly.
> L63: Run PasteGuard as a local proxy:

## 星数曲线

```mermaid
xychart-beta
    title "sgasser/pasteguard 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 834 --> 865
    line [836, 837, 836, 837, 838, 839, 844, 845, 848, 851, 852, 853, 854, 857, 858, 859, 860, 861, 862, 863]
```

2026-11-18 836 → 2026-12-17 863（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ec1369da6782` · [字段定义](../../DATASET.md)*
