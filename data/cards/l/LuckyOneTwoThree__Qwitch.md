# LuckyOneTwoThree/Qwitch

⭐ 27 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LuckyOneTwoThree/Qwitch) · 组织维护 · 中文 README

**给多账号 AI 工具用户的本机额度管理与本地网关**

一款本地优先的桌面应用，用于管理多个 AI 订阅工具账号：读取并展示 Codex、Claude Pro/Max、GitHub Copilot、Trae 等 11 个订阅工具的滑动窗口额度与签到状态，支持桌面与 CLI 客户端的登录切换。内置只监听 127.0.0.1 的本地网关，在 OpenAI Chat/Responses 与 Anthropic Messages 协议间互转，按号池规则选号转发，并直接写入 Claude Code、Codex、OpenCode 等 Agent 的配置文件。凭据以 AES-256-GCM 加密存本机 SQLite，不做云端同步，Claude 订阅默认不开放跨工具代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地网关三协议互转（OpenAI Chat/Responses/Anthropic Messages），含号池选号与 429/401 故障转移
- 11 个内置订阅工具的额度查看、签到领取与事务式登录切换
- 直接写入 Claude Code、Codex、OpenCode 等 9 类客户端配置，改前加密备份、可一键还原
- 插件架构 V2 支持声明式/脚本插件扩展入口与出口

## 适用场景

- 同时使用多个 AI 订阅工具账号，集中查看额度与签到
- 在 Claude Code、Codex 等 Agent 间切换登录账号
- 通过本地网关把订阅模型接入多个 CLI 客户端并记录用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Qwitch is a local-first desktop app for managing multiple AI tool accounts and serving their subscription models a
> L41: - **本地网关**：只监听 `127.0.0.1:8187`（默认关闭），在 OpenAI Chat / Responses / Anthropic Messages 之间双向互转，按号池规则选号转发并具备长流保活；每个 Age
> L42: - **Agent 接入**：直接写入内置桌面/CLI 客户端（Claude Code CLI、Codex、OpenCode、Claude Desktop、DeepSeek Harness、MiMo Code、MiniMax Co

## 星数曲线

```mermaid
xychart-beta
    title "LuckyOneTwoThree/Qwitch 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 29
    line [5, 7, 9, 10, 11, 13, 14, 16, 17, 20, 21, 22, 24, 26, 27, 27]
```

2026-11-27 5 → 2026-12-25 27（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2bbfadb2ecf0` · [字段定义](../../DATASET.md)*
