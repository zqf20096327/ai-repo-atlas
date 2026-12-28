# firstdreamlh/wechat-ilink-muse-kit

⭐ 17 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/firstdreamlh/wechat-ilink-muse-kit) · 个人维护 · 中文 README

**把 Muse AI 本体接入微信的 iLink 桥接工具包**

通过腾讯 iLink/ClawBot 通道扫码绑定微信 bot，将收到的消息转发给 Muse AI 本体（或任意 OpenAI 兼容接口），回复再发回微信，支持定时主动推送与断线自检。本仓库是 gfydfhcf/wechat-ilink-muse-bridge 的交付层 fork：协议实现沿用上游，新增面向'接手安装的 AI'的中文 runbook、install.sh 一键自检与 systemd 部署、QR_URL 渲染 PNG 的工具。MIT 许可，非腾讯或 Muse 官方项目，仅限个人自用。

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

- 扫码绑定微信 bot，长轮询收发消息，无需公网 IP
- 面向 AI 安装者的中文 runbook（AGENTS.zh.md）与一键自检 install.sh
- hook 版接 Muse 本体，daemon 版接任意 OpenAI 兼容接口
- 定时主动推送与 health/smoke-test 验收命令

## 适用场景

- 让微信里的 AI 助手每天定时推送晨报、晚间速报
- 在 VPS/NAS 上常驻部署一个接 Muse 的微信机器人
- 把上游桥接仓库交给 AI 安装时提供中文交接手册与自检

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4: 消息转发给 Muse 本体（有记忆、有工具的那个 AI），回复再发回微信。
> L9: > scan-to-bind a WeChat bot, forward messages to your Muse agent,
> L121: daemon 版可接任意 OpenAI 兼容接口。一个微信 bot 只能有一个长轮询驱动，两版不要同时跑。

## 星数曲线

```mermaid
xychart-beta
    title "firstdreamlh/wechat-ilink-muse-kit 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 18
    line [6, 9, 10, 11, 15, 17]
```

2026-12-18 6 → 2026-12-28 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8fddca97372d` · [字段定义](../../DATASET.md)*
