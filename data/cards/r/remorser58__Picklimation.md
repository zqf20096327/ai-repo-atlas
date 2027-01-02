# remorser58/Picklimation

⭐ 19 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/remorser58/Picklimation) · [官网](https://github.com/remorser58/Picklimation) · 个人维护 · 中文 README

**把 Pickle 接入本地 OpenAI 兼容 API、CLI 与 MCP 服务器的桥接工具**

Picklimation 通过多种后端（macOS 辅助功能桥接、Android ADB/DroidPod、实验性浏览器模式、远程 Connector）将 Pickle 应用暴露为本地 OpenAI 兼容 API（/v1/chat/completions、/v1/responses）与 MCP 服务器，并提供 pickle2cli.py 命令行提交提示、管道文本与附件。支持多账号设备/浏览器池、账号级请求路由、工作区工具与回环隔离的安全机制。需 macOS 或 Linux 上的 Python 3.10+，无外部 Python 包依赖。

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

- 提供 OpenAI 兼容本地 API（Chat Completions、Responses）与 MCP 服务器端点
- 四种后端：macOS Accessibility 桥接、Android ADB/DroidPod、浏览器 CDP、远程 Connector 队列
- 多账号设备/浏览器池，按 X-Worker-Account 或 account 字段路由请求
- 单次发送 receipt.json 回执与不确定时挂起，避免重复派发

## 适用场景

- 在终端用 pickle CLI 向 Pickle 提问并附带文件与标准输入
- 将 Pickle 以 MCP 工具形式接入本地 agent 客户端
- 多账号场景下为每个账号绑定独立设备或浏览器配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Picklimation (핔동화)** connects Pickle to a local OpenAI-compatible API for Chat Completions and Responses, a Python
> L63: ## Owner HTTP API & OpenAI Clients (`http://127.0.0.1:8085/v1`)
> L70: |Endpoints|`/v1/chat/completions`, `/v1/responses`, `/v1/jobs`, `/v1/accounts`, `/v1/quota`, `/v1/readiness`, `/v1/

## 星数曲线

```mermaid
xychart-beta
    title "remorser58/Picklimation 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-12-17 14 → 2027-01-02 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6111b31416d6` · [字段定义](../../DATASET.md)*
