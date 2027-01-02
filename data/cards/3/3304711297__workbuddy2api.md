# 3304711297/workbuddy2api

⭐ 51 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/3304711297/workbuddy2api) · 个人维护 · 中文 README

**腾讯 WorkBuddy 订阅转本地三协议 API 网关，供 Coding Agent 接入**

以 Tauri v2 桌面应用形式提供的本地 API 网关：用户在浏览器完成腾讯 WorkBuddy/CodeBuddy 网页授权后，可将订阅额度转换为 OpenAI Chat、Anthropic Messages、OpenAI Responses 三种标准本地端点（默认 127.0.0.1:8787），供 Claude Code CLI、Codex CLI、Cline 等客户端直接配置使用。提供多账号分层调度、429 自动切号、用量统计与请求快照调试台；凭据仅存本机，默认仅回环监听。提供 Windows NSIS 安装包，源码构建需 Node.js 与 Rust。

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
- 多账号调度：到期日优先分层、Failover 毫秒级切号、轮询负载均衡
- 用量分析下钻与最近 200 条请求快照调试台
- 凭据仅本地存储，Host+Origin 双校验与日志自动脱敏

## 适用场景

- 让 Claude Code CLI / Codex CLI 通过本地端点使用 WorkBuddy 订阅额度
- 统一管理多个 CodeBuddy 账号并自动按到期日调度消耗
- 在 Cherry Studio、NextChat 等 OpenAI 兼容客户端中接入本地网关
- 排查 Agent 调用失败原因并重放请求快照

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A standalone Tauri v2 desktop console & local tri-protocol API gateway converting Tencent WorkBuddy / CodeBuddy su
> L94: ### 🔄 原生三协议全兼容 (Tri-Protocol Engine)
> L125: |**Anthropic Messages 协议**|`POST /v1/messages`|**Claude Code CLI**, Cline, Roo Code, Anthropic SDK|`x-api-key: <ke

## 星数曲线

```mermaid
xychart-beta
    title "3304711297/workbuddy2api 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 52
    line [34, 35, 36, 38, 39, 41, 44, 46, 47, 48, 50, 51, 51]
```

2026-12-03 34 → 2027-01-02 51（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `aa6aaf17f4d8` · [字段定义](../../DATASET.md)*
