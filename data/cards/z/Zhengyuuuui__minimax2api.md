# Zhengyuuuui/minimax2api

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Zhengyuuuui/minimax2api) · 个人维护 · 中文 README

**给开发者的 MiniMax Agent 账号池反代网关，转换为 OpenAI/Anthropic API**

本地 API 代理服务，将 MiniMax Agent 网页版底层接口转换为 OpenAI Chat Completions 与 Anthropic Messages 协议（含 SSE 流式）。核心机制：多账号池按策略调度、故障转移、健康冷却；OAuth2 设备码流程浏览器一键登录入池；Token 保活（30 分钟巡检、提前 40 分钟续期）；每日签到与额度刷新；控制台提供视频生成异步任务。限制：服务本身无鉴权，仅监听本机；通过人机验证的自动注册实现不随仓库开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双协议对外：/v1/chat/completions（OpenAI）与 /v1/messages（Anthropic），支持流式 SSE
- 多账号池调度：凭据入池、故障转移、健康冷却、并发租约管理
- OAuth2 设备码流程（PKCE S256）浏览器一键登录，Token 保活与邮箱密码兜底续期
- 管理控制台：号池/模型/签到/审计/视频/设置，SQLite 持久化，运行时热更新

## 适用场景

- 把 MiniMax Agent 账号转成 OpenAI/Anthropic 兼容接口供本地客户端调用
- 批量管理多个 MiniMax 账号的签到、额度与保活
- 通过控制台提交视频生成任务并跟踪异步出片进度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > MiniMax Agent 多账号反代网关 — 账号池调度、设备指纹对齐官方客户端、双认证路径（Web JWT / 设备流 OAuth）、浏览器一键登录、支持 OpenAI / Anthropic 协议与标准客户端。
> L154: 一个本地 API 代理服务，将 **MiniMax Agent 网页版**（`agent.minimax.io`）的底层接口转换为标准的 OpenAI / Anthropic 协议格式。
> L161: - **协议转换**：OpenAI Chat Completions + Anthropic Messages，支持流式（SSE）

## 星数曲线

```mermaid
xychart-beta
    title "Zhengyuuuui/minimax2api 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-26 15 → 2026-12-25 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d57cda8e0540` · [字段定义](../../DATASET.md)*
