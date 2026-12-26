# LuckyOneTwoThree/Qwitch

⭐ 27 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/LuckyOneTwoThree/Qwitch) · 个人维护 · 中文 README

**为多 AI 订阅账号用户提供本地额度管理与网关接入工具**

Qwitch 是一个 local-first 桌面应用，用于管理多个 AI 订阅工具账号：提供 5h/7d 滑动窗口、月度额度与签到状态查看，事务式切换桌面与 CLI 登录，内置 11 个订阅工具走 Rust 原生协议。本地网关只监听 127.0.0.1，支持 OpenAI Chat / Responses / Anthropic Messages 三协议互转、号池调度与故障转移，把订阅模型与 API Key 接入 Claude Code、Codex、OpenCode 等客户端。账号与凭据以 AES-256-GCM 加密存储于本机 SQLite，不提供云端同步与团队共享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地多协议网关：OpenAI Chat / Responses / Anthropic Messages 双向互转，支持流式、多模态与工具调用
- 11 个内置订阅工具与额度签到管理，429 冷却换号、401 自动刷新凭据的号池调度
- 事务式桌面/CLI 切号：备份、写入、拉起、存活确认，失败自动回滚
- 加密备份与跨机迁移（PBKDF2 + AES-256-GCM），支持 12 类资产

## 适用场景

- 同时使用多个 AI 订阅账号时查看额度、领取签到并切换登录
- 把订阅模型通过本地网关接入 Claude Code、Codex 等 Agent 客户端
- 管理多厂商 API Key 的号池与主备路由
- 换机时加密迁移账号资产

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Qwitch is a local-first desktop app for managing multiple AI tool accounts and serving their subscription models a
> L41: - **本地网关**：只监听 `127.0.0.1:8187`（默认关闭），在 OpenAI Chat / Responses / Anthropic Messages 之间双向互转，按号池规则选号转发并具备长流保活；每个 Age

## 星数曲线

```mermaid
xychart-beta
    title "LuckyOneTwoThree/Qwitch 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 29
    line [5, 7, 9, 10, 11, 13, 14, 16, 17, 20, 21, 22, 24, 26, 27, 27]
```

2026-11-27 5 → 2026-12-26 27（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1d579b061e65` · [字段定义](../../DATASET.md)*
