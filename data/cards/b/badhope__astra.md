# badhope/astra

⭐ 51 · Go · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/badhope/astra) · [官网](https://xingji.badhope.top) · 个人维护 · 中文 README

**自托管 AI 网关+Agent 工作台：聚合模型接入与多步任务执行**

Astra 将 OpenAI 兼容模型网关与 Codex 风格 Agent 工作台合并为单一产品：网关侧提供模型路由、渠道适配、配额计费、缓存计费、渠道健康检查与请求日志；Agent 侧支持规划、步数限制、循环检测、沙箱文件与 shell 工具、网页抓取、浏览器自动化、MCP、子代理、检查点与定时任务。内置基于实测流量的模型市场（对比 70 个模型 317 条路由的价格与速度）。运营者可仅做 API 中转，也可关闭中转转为订阅制 Agent 服务。基于 New API 构建，AGPLv3，仅限学习与研究用途。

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

- OpenAI 兼容 /v1 端点，共享账户、余额与用量记录
- 实测模型市场：价格、缓存命中与吞吐量排行
- Agent 引擎含沙箱工具、MCP、子代理与检查点
- 网关与 Agent 解耦，支持自带上游 URL 与 API key

## 适用场景

- 自托管一个聚合多上游模型的 API 网关
- 给团队提供带计费与配额的模型中转服务
- 用 Agent 工作台执行多步代码与文件任务

## 场景标签

`模型网关` `浏览器自动化` `网页抓取` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An AI gateway and an Agent workspace, built as one product.**
> L11: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L45: Astra exposes an OpenAI-compatible `/v1` endpoint and a guided path from creating a key, copying the endpoint, choo

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 48 --> 52
    line [49, 51, 51]
```

2026-12-21 49 → 2026-12-23 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60fc5ff1916e` · [字段定义](../../DATASET.md)*
