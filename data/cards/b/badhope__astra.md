# badhope/astra

⭐ 51 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/badhope/astra) · [官网](https://xingji.badhope.top) · 个人维护 · 中文 README

**自托管 AI 网关与 Agent 工作区：统一密钥、模型市场与多步任务**

将 OpenAI 兼容模型网关与 Codex 风格 Agent 工作区合并在同一代码库：网关侧提供模型路由、渠道适配、配额计费、缓存核算与渠道健康检查；Agent 侧支持规划、步数限制、循环检测、沙箱文件/Shell 工具、网页抓取、浏览器自动化、MCP 服务器、子代理与定时任务等。两部分解耦，用户可自带上游 URL 与 API key。需 Go 与 Bun 从源码构建，或用 Docker/Compose 部署（PostgreSQL + Redis）。基于 New API 构建，遵循 AGPL-3.0。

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

- OpenAI 兼容 /v1 端点，内置从建密钥到实测请求的引导流程
- 模型市场展示价格、缓存命中与实测吞吐（70 模型 / 317 路由）
- Agent 支持规划、沙箱工具、MCP、子代理、检查点与定时任务
- systemd 沙箱 + 域名白名单出口代理控制 Agent 网络访问

## 适用场景

- 自托管一个聚合多上游的 OpenAI 兼容 API 网关
- 通过计费、配额与渠道管理运营 API 中转服务
- 把多步代码与文件任务交给带沙箱的 Agent 工作区执行

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L45: Astra exposes an OpenAI-compatible `/v1` endpoint and a guided path from creating a key, copying the endpoint, choo

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 48 --> 52
    line [49, 51, 51]
```

2026-12-21 49 → 2026-12-24 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0e861c57c6da` · [字段定义](../../DATASET.md)*
