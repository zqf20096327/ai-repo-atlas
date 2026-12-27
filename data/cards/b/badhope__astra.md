# badhope/astra

⭐ 51 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/badhope/astra) · [官网](https://astra.badhope.top) · 个人维护 · 中文 README

**自托管 AI 网关+Agent 工作台：一账号管模型接入与多步任务**

以单一代码库提供 OpenAI 兼容模型网关与 Codex 风格 Agent 工作台：网关侧含路由、渠道适配、配额计费、缓存统计与渠道健康检查；Agent 侧支持规划、步数限制、沙箱文件/Shell 工具、网页抓取、浏览器自动化、MCP、子代理与团队、工作区与检查点。运营侧提供请求日志、财务视图、工单与告警。模型市场展示价格、缓存命中与实测吞吐（在线实例覆盖 70 模型/317 路由）。基于 New API 二次开发，AGPL-3.0，Go+Bun 从源码构建，提供 Docker Compose 部署。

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

- OpenAI 兼容 /v1 端点与从建钥到实测请求的引导流程
- Agent 引擎：规划、沙箱工具、MCP、子代理、检查点、定时任务
- 模型市场按价格、缓存命中与实测速度比较模型
- 网关与 Agent 解耦，可关闭中转仅订阅制运营

## 适用场景

- 自托管统一的模型网关，管理多渠道 API key 与计费
- 把多步骤代码/文件任务交给 Agent 工作台执行
- 按实测吞吐与价格比较和选择模型路由
- 搭建订阅制 Agent 服务而不重建基础设施

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L21: - **An Agent that can carry a task through.** The engine supports planning, configurable step limits, loop detectio

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 48 --> 52
    line [49, 51, 51]
```

2026-12-21 49 → 2026-12-27 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `58e4596dfb1b` · [字段定义](../../DATASET.md)*
