# LuckyOneTwoThree/Qwitch

⭐ 27 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LuckyOneTwoThree/Qwitch) · 个人维护 · 中文 README

**给多账号 AI 工具用户的本地额度管理与网关切换器**

一款 local-first 桌面应用，用于管理多个 AI 订阅工具（Codex、GitHub Copilot、Claude Pro/Max、Trae CN 等）的账号额度、签到与桌面/CLI 登录切换，并通过仅监听 127.0.0.1 的本地三协议网关（OpenAI Chat / Responses / Anthropic Messages 互转）与号池，把订阅模型和 API Key 接入 Claude Code、Codex、OpenCode 等客户端。凭据以 AES-256-GCM 加密存于本机 SQLite，支持加密备份与跨机迁移；提供悬浮驾驶舱、额度预警与路由用量看板。明确不做云端同步、团队共享或绕过平台计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地三协议网关在 OpenAI / Anthropic 协议间双向互转，按号池规则选号转发
- 事务式桌面/CLI 切号：备份、写入、存活确认，失败自动回滚
- 凭据 AES-256-GCM 加密存本机，主密钥放系统钥匙串，不上云
- 插件架构支持入口/出口插件，外部插件默认不加载并校验 SHA-256

## 适用场景

- 同时使用多个 AI 订阅账号时统一查看额度并切换登录
- 把订阅额度经本地网关接入 Claude Code、Codex 等 Agent 客户端
- 通过用量看板与驾驶舱观察各 Agent 的速度、延迟与故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Qwitch is a local-first desktop app for managing multiple AI tool accounts and serving their subscription models a
> L41: - **本地网关**：只监听 `127.0.0.1:8187`（默认关闭），在 OpenAI Chat / Responses / Anthropic Messages 之间双向互转，按号池规则选号转发并具备长流保活；每个 Age
> L205: 上游资产分两类：**内置订阅工具**（含国际版与国内版），以及独立管理的**API 资产**——**多厂商预设**（国际官方 / 聚合中转 / 本地自定义 / Coding Plan / 国内官方，清单以 `src/types/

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c69f1b03d82f` · [字段定义](../../DATASET.md)*
