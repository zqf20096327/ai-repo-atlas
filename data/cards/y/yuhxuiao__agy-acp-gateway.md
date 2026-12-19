# yuhxuiao/agy-acp-gateway

⭐ 39 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuhxuiao/agy-acp-gateway) · 个人维护 · 中文 README

**将 Google Antigravity CLI 转为多协议 API 的 Go 网关**

单二进制 Go 网关，把官方 Google Antigravity CLI（agy）的上游流量转换为 Anthropic、OpenAI、Gemini 三种标准 API 端点，并在 ：18891 提供 Web 管理台做多 Google 账号池管理：支持逐账号 HTTP/SOCKS5 代理、模型白名单、受限 API key 与备用故障转移，提供 round-robin/fill-first/weighted-rr 等 5 种路由模式。9 个模型含 8 个对话模型与 1 个图像生成模型。面向需要把 agy 接入 Claude Code、Codex、Cursor 等客户端的开发者。要求 Go 1.26+（源码构建）与已安装的官方 agy CLI；Python 3.10+ 用于 900K 上下文补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时暴露 Anthropic /v1/messages、OpenAI chat/responses/images 与 Gemini /v1beta 端点
- Web 控制台多账号池：逐账号代理、白名单、受限 key、Standby 备用转移
- 多轮对话粘滞路由：Turn 2 起固定账号以保持 prompt cache
- 单静态二进制内置 Web UI，空闲 worker 自动休眠

## 适用场景

- 让 Claude Code / Codex / Cursor 通过本地网关调用 agy 上游
- 集中管理多个 Google 账号并按策略路由请求
- 为客户端提供兼容 OpenAI 格式的图像生成/编辑接口

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Turn the Google Antigravity CLI (<code>agy</code>) into standard Anthropic, OpenAI, and Gemini APIs, with a web con
> L20: The gateway serves AI APIs on `:18890` and a web admin console on `:18891`. All upstream traffic goes directly thro
> L24: - **Multi-Account Pool (`:18891`)**: Manage multiple Google accounts in one place, with per-account HTTP/SOCKS5 pro

## 星数曲线

```mermaid
xychart-beta
    title "yuhxuiao/agy-acp-gateway 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 42
    line [6, 7, 9, 10, 12, 13, 15, 22, 26, 27, 29, 31, 32, 33, 34, 36, 37, 38, 39, 39]
```

2026-11-20 6 → 2026-12-19 39（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f2c1031e6d83` · [字段定义](../../DATASET.md)*
