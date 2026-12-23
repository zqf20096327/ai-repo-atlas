# 3304711297/workbuddy2api

⭐ 48 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/3304711297/workbuddy2api) · 个人维护 · 中文 README

**将腾讯 WorkBuddy 订阅转成本地三协议 API 网关的桌面工具**

基于 Tauri v2 的桌面控制台与本地 API 网关，将腾讯 WorkBuddy / CodeBuddy 订阅授权转换为 OpenAI Chat、Anthropic Messages 与 OpenAI Responses 三种标准端点，供 Codex CLI、Claude Code CLI、Cline 等客户端接入。提供多账号到期日分层调度、429 毫秒级 Failover、夜间限免时段感知、用量 SVG 趋势图与请求快照调试台；凭据仅存本机，默认绑定 127.0.0.1，含 CSRF/DNS Rebinding 防护与日志脱敏。提供 NSIS 安装包（内置 Rust 边车，无需 Python）与源码构建两种方式。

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
- 多账号调度：到期日优先分层、Failover 切号、轮询负载均衡
- 100% 本地运行存储，默认回环绑定与 Host+Origin 双校验防护
- 900+ 项自动化契约测试，MIT 协议开源

## 适用场景

- 用 WorkBuddy 订阅额度驱动 Claude Code / Codex CLI 做 coding agent 工作流
- 在 Cherry Studio、NextChat 等 OpenAI 兼容客户端中使用本地网关端点
- 管理多个账号额度并避免临期作废与 429 频控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A standalone Tauri v2 desktop console & local tri-protocol API gateway converting Tencent WorkBuddy / CodeBuddy su
> L87: ### 🔄 原生三协议全兼容 (Tri-Protocol Engine)
> L112: 本地服务默认监听 `http://127.0.0.1:8787`，提供以下标准 API 与工具端点：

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6eeb906b26ad` · [字段定义](../../DATASET.md)*
