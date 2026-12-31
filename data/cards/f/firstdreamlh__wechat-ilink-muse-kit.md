# firstdreamlh/wechat-ilink-muse-kit

⭐ 25 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/firstdreamlh/wechat-ilink-muse-kit) · 个人维护 · 中文 README

**把 Muse AI 本体接入微信的 iLink 桥接工具包**

基于上游 gfydfhcf/wechat-ilink-muse-bridge（MIT）的交付层 fork，协议实现原样沿用：通过腾讯 iLink/ClawBot 通道扫码绑定微信 bot，35 秒长轮询收发消息，转发给 Muse 本体处理后回微信。本 fork 补充中文安装手册 AGENTS.zh.md、install.sh 一键自检与 systemd 部署、二维码链接转 PNG 渲染、v1.1 主动推送配额计数与失败自动补发、看门狗保活说明。非官方项目，仅限个人自用，禁止群发。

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
- 中文 runbook AGENTS.zh.md 面向接手安装的 AI，含验收标准与排错表
- install.sh 一键自检与 systemd 服务部署，health/smoke-test 验收命令
- 定时主动推送：配额计数、失败入队、主人发消息后自动补发

## 适用场景

- 在微信里与自己的 Muse AI 助手对话
- 用 cron 定时往微信推送每日科技晨报/晚间速报
- 在 VPS/NAS 上常驻部署一个不挂个人号的微信机器人

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **怎么把 Muse 接到微信？** 用腾讯 iLink / ClawBot 通道扫码绑定一个微信 bot，
> L49: |`AGENTS.zh.md`|面向"接手安装的 AI"的中文 runbook：判断装哪种、登录绑定顺序、验收标准、排错表、红线、回报格式。自包含，不依赖任何外部上下文。|
> L88: |只有常驻进程（VPS / NAS / 小主机）|`bash install.sh --service` → `deploy/ilink-bot.service`|任意 OpenAI 兼容接口|

## 星数曲线

```mermaid
xychart-beta
    title "firstdreamlh/wechat-ilink-muse-kit 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 26
    line [6, 9, 10, 11, 15, 17, 25, 25]
```

2026-12-18 6 → 2026-12-31 25（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a228bae9dfb7` · [字段定义](../../DATASET.md)*
