# 3304711297/workbuddy2api

⭐ 38 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/3304711297/workbuddy2api) · 个人维护 · 中文 README

**将腾讯 WorkBuddy 订阅转为本地三协议 API 网关的桌面控制台**

基于 Tauri v2 的桌面应用与本地 API 网关：网页授权后无需安装原版客户端，将腾讯 WorkBuddy / CodeBuddy 订阅能力转换为 OpenAI Chat、OpenAI Responses 与 Anthropic Messages 三种标准端点，供 CLI 与客户端接入。内置多账号调度（到期日分层、429 自动切号、轮询）、用量统计与请求快照调试台，全部凭据仅存本机，默认监听 127.0.0.1。Windows 提供内置 Python 运行时的 NSIS 安装包；源码构建需 Node.js、Rust 与 Python。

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

- 原生提供 /v1/chat/completions、/v1/messages、/v1/responses 三协议端点
- 多账号分层调度、Failover 切号与配置热加载
- 用量趋势图表与最近 200 条请求快照调试台
- 凭据本地存储、Host/Origin 双校验与日志自动脱敏

## 适用场景

- 让 Claude Code、Codex CLI 通过本地端点使用 WorkBuddy 订阅额度
- 在 Cherry Studio、NextChat 等 OpenAI 兼容客户端中接入
- 管理多个账号的额度消耗与到期时间

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A standalone Tauri v2 desktop console & local tri-protocol API gateway converting Tencent WorkBuddy / CodeBuddy su
> L113: 本地服务默认监听 `http://127.0.0.1:8787`，提供以下标准 API 与工具端点：

## 星数曲线

```mermaid
xychart-beta
    title "3304711297/workbuddy2api 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23 --> 39
    line [24, 25, 26, 27, 30, 31, 32, 33, 34, 35, 36, 38, 38]
```

2026-11-12 24 → 2026-12-11 38（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3ba27db0a88e` · [字段定义](../../DATASET.md)*
