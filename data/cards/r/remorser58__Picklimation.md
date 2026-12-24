# remorser58/Picklimation

⭐ 18 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/remorser58/Picklimation) · [官网](https://github.com/remorser58/Picklimation) · 个人维护

**把 Pickle 接入本地 OpenAI 兼容 API、CLI 与 MCP 服务器的桥接工具**

Picklimation 将 Pickle 应用连接为本地 OpenAI 兼容 API（Chat Completions/Responses）并提供 Python CLI 与 MCP 服务器。支持四种后端：macOS Accessibility 桥接、Android/DroidPod 的 adb UIAutomator、实验性浏览器模式与远程 Connector 工作队列。提供多账户设备/浏览器池、请求按账户路由、确认提示需人工审批、中断请求记录回执并暂停路由。需 Python 3.10+，运行于 macOS/Linux，无外部 Python 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 OpenAI 兼容 API：/v1/chat/completions 与 /v1/responses 端点
- MCP 服务器提供队列、设备观察/控制与工作区工具
- 多账户设备与浏览器池，可用 X-Worker-Account 头路由请求
- 单发送回执机制避免重复提示，确认提示需人工审批

## 适用场景

- 把 Pickle 以 OpenAI 兼容接口接入现有客户端
- 通过 MCP 在 agent 流程中调用 Pickle 任务队列
- 多设备多账户环境下的本地任务调度

## 场景标签

 · 领域:LLM 基础设施/本地 API 桥接

## 证据(README 行号)

> L7: **Picklimation (핔동화)** connects Pickle to a local OpenAI-compatible API for Chat Completions and Responses, a Python
> L46: ## Owner HTTP API & OpenAI Clients (`http://127.0.0.1:8085/v1`)

## 星数曲线

```mermaid
xychart-beta
    title "remorser58/Picklimation 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-12-17 14 → 2026-12-24 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `07c3c131221c` · [字段定义](../../DATASET.md)*
