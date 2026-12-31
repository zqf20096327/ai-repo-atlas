# badhope/astra

⭐ 51 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/badhope/astra) · [官网](https://astra.badhope.top) · 个人维护 · 中文 README

**自托管 AI 网关+Agent 工作台：统一 API key、模型市场与多步 Agent**

将 OpenAI 兼容模型网关与 Codex 风格 Agent 工作台合入同一代码库：网关侧提供模型路由、渠道适配、配额计费、缓存记账、渠道健康检查与请求日志；Agent 侧支持规划、步数限制、循环检测、沙箱文件/Shell 工具、网页抓取、浏览器自动化、MCP、子 Agent 与定时任务。网关与 Agent 解耦，用户可自带上游 URL 和 API key。基于 New API 二次开发，AGPL-3.0 许可，Go+React 实现，支持源码构建或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1 端点，带 key 创建到实测请求的引导流程
- 模型市场展示价格、缓存命中率与实测吞吐排行（200+ 模型）
- Agent 支持规划、MCP、子 Agent、工作区、checkpoint 与审批
- systemd 沙箱+域名白名单 egress 代理控制 Agent 网络出口

## 适用场景

- 自托管一个带计费与用量记录的模型 API 中转
- 运营按订阅模式的 Agent 工作台服务
- 给团队统一发放 API key 并审计各渠道上游余额

## 场景标签

`模型网关` `浏览器自动化` `网页抓取` · 领域:Agent 开发

## 证据(README 行号)

> L13: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L47: Astra exposes an OpenAI-compatible `/v1` endpoint and a guided path from creating a key, copying the endpoint, choo
> L53: |Gateway|Model routing, channel adapters, protocol conversion, quotas, billing, request logging|`relay/`, `relaykit

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-31"]
    y-axis "stars" 48 --> 52
    line [49, 51, 51]
```

2026-12-21 49 → 2026-12-31 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `03c3ed49c3bd` · [字段定义](../../DATASET.md)*
