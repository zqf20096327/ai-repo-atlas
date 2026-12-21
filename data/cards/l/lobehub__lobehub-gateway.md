# lobehub/lobehub-gateway

⭐ 28 · Go · 推送 2026-12-14 · [GitHub](https://github.com/lobehub/lobehub-gateway) · 组织维护

**给自托管 LobeHub 的 Go 版网关：替代 Cloudflare 依赖**

LobeHub 网关服务的 Go 重实现，面向自托管部署，包含设备网关（路由设备连接、状态查询、工具调用、系统信息与 agent 运行请求）与 agent 网关（中继浏览器 WebSocket 会话与服务端推送事件）两个子项目，统一二进制可同时启动两者。保持与原 TypeScript/Cloudflare Workers 实现的公开 HTTP/WebSocket 行为兼容；以内存保存状态（设备指标历史限 48 小时，重启即失），不依赖 Redis/PostgreSQL 等外部服务。明确不支持管理 API、多实例协调、团队工作区等能力，水平扩展需自行增加协调层。提供 Linux amd64/arm64 预编译二进制、Docker 镜像与 Compose 配置。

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

- 统一二进制同时运行 agent 与 device 两个网关服务
- 无 Cloudflare Workers/外部运行时服务依赖，单实例内存态设计
- 提供 Linux amd64/arm64 预编译二进制与多架构 Docker 镜像
- 设备指标采样支持最长 48 小时内存历史查询

## 适用场景

- 自托管 LobeHub 时替代 Cloudflare 平台绑定部署网关
- 在无 Redis/PostgreSQL 等外部服务的环境运行网关
- 为 LobeHub 设备连接与 agent 事件推送提供路由中继

## 场景标签

 · 领域:LLM 基础设施/网关

## 证据(README 行号)

> L5: `lobehub-gateway-go` is a Go reimplementation of the LobeHub gateway services. It is intended for self-hosted deploy
> L42: |`device-gateway-go`|Implemented|Device gateway for routing LobeHub device connections, status queries, tool calls,
> L43: |`agent-gateway-go`|Implemented|Agent gateway for relaying browser WebSocket sessions and server-pushed agent event

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/lobehub-gateway 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-10", "2026-12-21"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 28, 28]
```

2026-11-22 27 → 2026-12-21 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ee2de5f4e37b` · [字段定义](../../DATASET.md)*
