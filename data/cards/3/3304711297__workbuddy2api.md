# 3304711297/workbuddy2api

⭐ 48 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/3304711297/workbuddy2api) · 个人维护 · 中文 README

**开发者工具：把腾讯 WorkBuddy 订阅转为本地标准 API 网关**

以 Tauri v2 桌面应用形态提供的本地 API 网关，无需安装原版客户端，通过浏览器网页授权获取凭据后，将腾讯 WorkBuddy / CodeBuddy 订阅能力转换为 OpenAI Chat、Anthropic Messages 与 OpenAI Responses 三种标准协议端点（默认监听 127.0.0.1:8787），供 Codex CLI、Claude Code CLI 等编码智能体直连使用。提供多账号到期日分层调度、429 Failover 切号、用量统计、请求快照调试台，以及本地凭据存储、CSRF/DNS Rebinding 防护与日志脱敏。NSIS 安装包内置 Rust 边车，无需 Python；亦可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生三协议端点：/v1/chat/completions、/v1/messages、/v1/responses
- 多账号到期日分层调度、Failover 切号与轮询负载均衡
- 凭据 100% 本机存储，含回环绑定、Host+Origin 双校验与日志脱敏
- 用量分析下钻与最近 200 条请求快照调试台

## 适用场景

- 让 Codex CLI / Claude Code CLI 通过本地网关使用 WorkBuddy 订阅模型
- 管理多个 WorkBuddy 账号并优先消耗临期额度
- 在 Cherry Studio、Cline、NextChat 等客户端中统一接入本地 API 地址
- 排查请求失败原因并回放脱敏后的历史请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A standalone Tauri v2 desktop console & local tri-protocol API gateway converting Tencent WorkBuddy / CodeBuddy su
> L87: ### 🔄 原生三协议全兼容 (Tri-Protocol Engine)
> L139: > **零 Python 运行时依赖的原生 Rust 内核**：NSIS 安装包（`workbuddy2api_x.y.z_x64-setup.exe`）直接内置静态编译的 Safe Rust 边车可执行文件（`workbudd

## 星数曲线

```mermaid
xychart-beta
    title "3304711297/workbuddy2api 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 29 --> 49
    line [30, 31, 32, 33, 34, 35, 36, 38, 39, 41, 44, 46, 47, 48, 48]
```

2026-11-24 30 → 2026-12-23 48（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `486963ecfb01` · [字段定义](../../DATASET.md)*
