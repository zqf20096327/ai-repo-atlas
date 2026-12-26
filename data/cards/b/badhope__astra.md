# badhope/astra

⭐ 51 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/badhope/astra) · [官网](https://astra.badhope.top) · 个人维护 · 中文 README

**给运营者提供模型网关与 Agent 工作区一体的自托管平台**

Astra 将 OpenAI 兼容模型网关与 Codex 风格 Agent 工作区合并在同一代码库：网关侧提供模型路由、渠道适配、配额计费、缓存核算与渠道健康检查；Agent 侧支持规划、步骤限制、沙箱文件与 shell 工具、网页抓取、浏览器自动化、MCP、子代理与定时任务。用户可自带上游 URL 与 API key。基于 New API 二次开发，AGPL-3.0 许可，Go 构建，支持 Docker Compose 部署。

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

- OpenAI 兼容 /v1 端点与引导式密钥创建-测试流程
- 实测流量支撑的模型市场：价格、缓存命中率与吞吐榜
- Agent 引擎含沙箱网络出口（域名白名单 egress proxy）
- 支持独立 Agent worker 横向扩容与复用数据库队列

## 适用场景

- 自托管一个带计费与配额的模型 API 中转网关
- 给团队提供可执行多步任务的 Agent 工作区
- 按实测吞吐与价格对比选择模型路由

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L51: |Gateway|Model routing, channel adapters, protocol conversion, quotas, billing, request logging|`relay/`, `relaykit
> L52: |Agent|Planning, tool loop, sandbox, MCP, skills, subagents, workspaces, checkpoints, schedules, GitHub/CI|`control

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 48 --> 52
    line [49, 51, 51]
```

2026-12-21 49 → 2026-12-26 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1c08a7335a5e` · [字段定义](../../DATASET.md)*
