# Echiiiro453/muse-gateway

⭐ 23 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Echiiiro453/muse-gateway) · [官网](https://github.com/Echiiiro453/muse-gateway#readme) · 个人维护

**把 Muse 会话转为 OpenAI/Anthropic 兼容本地 API 网关**

本地运行的 API 网关，将浏览器登录的 Muse（Meta）会话以 OpenAI 与 Anthropic 兼容的 HTTP 接口暴露出来，支持流式、原生工具调用、会话隔离与视觉输入；传输层使用逆向实现的 Noise XX 与 protobuf 协议。通过 venv+pip、Windows 配置助手或 Docker Compose 安装，依赖导出的 Netscape 格式 cookie（可完全访问账号，README 提示勿共享）。默认仅绑定回环地址，强制 API key，支持速率限制、预热连接池与实时仪表盘。README 标注状态为 experimental，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic 兼容接口（chat/completions、messages、responses、images/generations）
- 原生工具调用：通过 device_commands/client.invoke 协议而非提示注入
- 每会话独立 Muse 连接，配合预热待机连接池降低首轮延迟
- 本地安全机制：回环绑定、强制 API key、按 key 令牌桶限速

## 适用场景

- 让 OpenCode/Claude Code/Codex 等 agent 工具接入 Muse 会话作为模型后端
- 本地开发中用 OpenAI/Anthropic SDK 调用 Muse 完成对话与工具调用
- 为多会话并行的 agent 任务提供隔离连接与限速控制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Local gateway that exposes a logged-in Muse (Meta) session as an
> L23: |OpenAI-compatible API|`POST /v1/chat/completions` (stream + JSON), `GET /v1/models`|
> L25: |Native tool calling|Model invokes tools through the daemon's `device_commands` / `client.invoke` protocol — no pro

## 星数曲线

```mermaid
xychart-beta
    title "Echiiiro453/muse-gateway 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 23
    line [4, 6, 11, 13, 14, 16, 17, 22, 22]
```

2026-12-16 4 → 2027-01-02 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ab29181ef0c7` · [字段定义](../../DATASET.md)*
