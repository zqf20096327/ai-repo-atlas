# yangfeng20/pi-wechat-session-hub

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/yangfeng20/pi-wechat-session-hub) · 个人维护 · 中文 README

**给 Pi 用户用微信远程管理本机多个 Pi 会话**

Pi 扩展，在独立后台 daemon 中运行微信 Gateway，使用户在微信中下发任务、由本机 Pi 执行并回传结果。关闭全部 Pi TUI 后会话仍可经微信继续，`/resume` 时自动完成前后台 owner 交接；支持多项目多会话（数字索引切换）、`/last` 只读上下文回顾（不调模型不耗 token）、`wx_notify` 通知通道及 24 小时窗口积压补发。安全上采用授权根目录白名单、未知命令 fail-closed、HMAC 鉴权且审计不记录正文与凭证。仅 Windows 支持可见 UI 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 daemon 使 Pi TUI 全部关闭后微信仍可收发消息
- 多项目多会话管理，稳定数字索引 + 会话名切换
- /last 只读回顾最近一轮对话，不调用模型不消耗 token
- wx_notify 工具与零依赖 CLI 允许任意程序推送微信通知

## 适用场景

- 外出时用手机微信远程给本机 Pi 下发任务并取回结果
- 同时推进多个项目的多个 Pi 会话并随时切换
- 构建、CI 等程序完成后向微信推送通知

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: Pi WeChat Session Hub 是一个 Pi 扩展, 用微信管理本机多个 Pi 会话. Gateway 在独立后台进程中运行, 不依赖启动命令所在的 Pi TUI.
> L16: - 微信远程下发任务, 由本机 Pi 执行, 结果回到微信
> L18: - 前后台与多 runtime 接入: Pi 自己管理会话分支; Hub 只选择微信消息的目标 Pi runtime

## 星数曲线

```mermaid
xychart-beta
    title "yangfeng20/pi-wechat-session-hub 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-19"]
    y-axis "stars" 19 --> 27
    line [21, 20, 22, 23, 26, 25, 25]
```

2026-11-20 21 → 2026-12-19 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fec1ba1bb326` · [字段定义](../../DATASET.md)*
