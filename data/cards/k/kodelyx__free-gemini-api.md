# kodelyx/free-gemini-api

⭐ 115 · Go · 推送 2026-11-19 · [GitHub](https://github.com/kodelyx/free-gemini-api) · [官网](https://github.com/kodelyx/free-gemini-api#readme) · 个人维护

**开源 Gemini 代理：以 OpenAI 兼容 API 免费接入 Google Gemini 4 模型**

用 Go 编写的本地代理服务器，将浏览器中的 Google Gemini 会话凭证（通过配套 Chrome 扩展提取 cookie）转换为 OpenAI 兼容的 REST 与流式 API，监听 127.0.0.1:8001。支持 hydrogen/neon 等 12 个模型别名、Neon 的 High/Medium/Low 思考深度控制、Agentic Task 模式切换、多账号池化负载均衡（1-100+ 账号、分层与冷却保护），提供 SQLite 用量统计与 Excel/JSON 导出，可作为 MCP 服务器运行。需要 Google 账号会话，Neon/Ultra 级模型依赖相应账号分层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API：/v1/chat/completions 流式接口，适配官方 OpenAI SDK
- 多账号池化：最少占用负载均衡、Free/Pro/Ultra 分层与冷却保护
- Chrome 扩展零配置 cookie 桥接（本地 WebSocket 同步）
- Pure Go 实现 HTTP/3 QUIC 与 TLS 1.3 指纹模拟

## 适用场景

- 把 Gemini 接入 Cursor、Cline 等编程工具作为后端
- 用本地 OpenAI SDK 调用 Gemini 并控制思考深度
- 管理多个 Google 账号做池化请求分发
- 统计 token 用量并导出成本报表

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  The open-source, drop-in OpenAI-compatible proxy engine that unlocks Google's official <ins>Gemini 4 Hydrogen</ins
> L36: |**🛡️ Distributed Account Pooling**|Connect 1 to 100+ accounts with automatic least-busy load-balancing, tier segre
> L140: |`POST`|`/v1/chat/completions`|OpenAI-compatible chat & streaming completions (Models: `hydrogen`, `neon-high`, `a

## 星数曲线

```mermaid
xychart-beta
    title "kodelyx/free-gemini-api 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12 --> 124
    line [21, 51, 58, 61, 64, 68, 71, 72, 75, 77, 80, 83, 84, 88, 92, 101, 102, 103, 106, 110, 112, 114, 115, 115]
```

2026-11-07 21 → 2026-12-07 115（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9b09119bb11e` · [字段定义](../../DATASET.md)*
