# DicSeek/today-omni-proxy

⭐ 3 · Rust · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/DicSeek/today-omni-proxy) · 个人维护 · 中文 README

**为 Codex CLI 和 OpenAI 兼容客户端提供 Today AI 反代网关**

基于 Rust 的本地协议网关，通过 Today AI 国服原生 Device Tool RPC 通道，将 Today AI 会话封装为 OpenAI Responses 与 Chat Completions 接口，服务 Codex CLI 及各类兼容客户端。提供多账号池、JWT 预刷新、本地 RPM/QPS/TPM 速率预算与熔断、L1/L2 会话恢复、多轮并行工具调用，以及零依赖的中文 Web 管理页。限个人学习与自用，禁止商业转售；MCP 工具与音视频内容块不支持；上游限制后不自动切换账号重发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /v1/responses 支持 SSE、思考摘要、并行函数调用与 apply_patch 自由格式工具
- 多账号池管理、设备槽位、JWT 后台预刷新与跨进程热加载
- L1 补帧与 L2 会话重建的流中断恢复机制
- 中文管理页与 health/live/ready 探针、DNS rebinding 防护

## 适用场景

- 让 Codex CLI 通过本地网关使用 Today AI 模型
- 为 OpenAI 兼容客户端统一暴露 Responses 与 Chat Completions 接口
- 多账号场景下管理额度、账号标签与速率预算
- 排查工具调用中断与会话恢复问题

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: `today-omni-proxy` 是一个基于 Rust 2024 的 **Today AI 本地协议网关**，通过 Today AI 国服原生设备工具通道（Device Tool RPC），为 **Codex CLI** 和各类
> L81: 在 `~/.codex/config.toml` 中添加供应商配置。设置 `env_key` 时，在启动 Codex 的终端中将 `TODAY_GW_API_KEY` 设为网关使用的同一密钥。网关未启用鉴权时，省略 `env_ke

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/today-omni-proxy 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9b6fb5b03051` · [字段定义](../../DATASET.md)*
