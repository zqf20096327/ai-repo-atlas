# mrexodia/logging-proxy

⭐ 24 · Go · 推送 2026-12-17 · [GitHub](https://github.com/mrexodia/logging-proxy) · 个人维护

**记录 LLM 请求/响应流量的反向代理与 HTTP 代理**

用 Go 编写的 HTTP 代理工具，同一二进制可运行两种监听器：基于 server/routes 配置的反向代理，以及可作 HTTP_PROXY 使用的正向代理（含 HTTPS MITM 解密）。请求与响应流量完整落盘为 JSONL/JSON 元数据与二进制流文件；配套只读 Web UI 与 HTTP API 可实时检索历史请求、解码 SSE 与 WebSocket 帧。路由支持注入/校验 API key，配置支持环境变量与 .env 文件解析，不支持热重载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一二进制提供反向代理与正向代理两种监听器，HTTPS 支持 MITM 解密记录
- 路由可注入后端凭证并校验多个客户端 key（client_keys 白名单）
- 只读 Web UI 实时展示请求头/体、SSE 事件与 WebSocket 帧检查
- MITM 自动生成 CA 层级，叶子证书 24 小时过期并含 CRL 分发点

## 适用场景

- 在本地与 LLM API 之间代理流量并完整记录请求/响应用于排查
- 为团队内的 LLM API 访问做 key 分发与吊销管理
- 事后检索历史 LLM 调用的头、体与流式事件

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: HTTP proxy tooling for capturing full request/response traffic.
> L7: 1. **Reverse proxy** from `server:` + `routes:`
> L8: 2. **Forward proxy** from `proxy:` for `HTTP_PROXY` / `HTTPS_PROXY`

## 星数曲线

```mermaid
xychart-beta
    title "mrexodia/logging-proxy 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-26"]
    y-axis "stars" 20 --> 25
    line [21, 24, 24]
```

2026-11-27 21 → 2026-12-26 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2b0f814dc434` · [字段定义](../../DATASET.md)*
