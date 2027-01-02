# badhope/astra

⭐ 50 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/badhope/astra) · [官网](https://astra.badhope.top) · 个人维护 · 中文 README

**自托管 AI 网关 + Agent 工作区，一个密钥管模型接入与多步任务**

将 OpenAI 兼容的模型网关与 Codex 风格的 Agent 工作区合并在一个代码库：网关侧提供模型路由、渠道适配、配额计费、缓存核算与请求日志；Agent 侧支持规划、步数限制、沙箱文件/Shell 工具、网页搜索抓取、MCP、子代理与团队、项目工作区与定时任务等。运营商可将网关作为 API 中转开放，也可关闭中转改为订阅制 Agent 服务。AGPL-3.0 许可，基于 New API 构建，提供 Docker Compose、源码编译与 Electron 桌面端部署方式。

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

- OpenAI 兼容 /v1 端点与从建密钥到实测请求的引导流程
- 实测数据的模型市场：展示价格、缓存命中与吞吐排行（当前比较 200+ 模型、200+ 路由）
- Agent 引擎支持 MCP、子代理、沙箱出站代理与域名白名单、检查点与审批提示
- 独立 Agent worker 可水平扩展，共享数据库队列并优雅退出

## 适用场景

- 自托管统一管理多个上游模型的 API 密钥、余额与用量
- 把多步骤代码/文件任务交给 Agent 工作区执行
- 面向用户开放模型中转服务并做渠道与计费运营

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Astra puts two pieces of infrastructure that usually live apart into one codebase: an OpenAI-compatible model gatew
> L53: |Gateway|Model routing, channel adapters, protocol conversion, quotas, billing, request logging|`relay/`, `relaykit
> L54: |Agent|Planning, tool loop, sandbox, MCP, skills, subagents, workspaces, checkpoints, schedules, GitHub/CI|`control

## 星数曲线

```mermaid
xychart-beta
    title "badhope/astra 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 52
    line [49, 51, 50, 50]
```

2026-12-21 49 → 2027-01-02 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `05ff115acf8d` · [字段定义](../../DATASET.md)*
