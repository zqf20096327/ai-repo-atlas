# jiunianyyds/traework2api-android

⭐ 23 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jiunianyyds/traework2api-android) · 个人维护 · 中文 README

**把 Trae 国服账号额度变成手机本地 OpenAI 兼容 API 的 Android 网关**

运行在 Android 手机上的本地 API 网关，把 Trae（trae.cn）账号额度暴露为 `/v1/chat/completions` 等 OpenAI 兼容接口，供 Chatbox、Cherry Studio、OpenAI SDK 等客户端连接使用。支持多账号保存与自动换号、积分临期优先策略、refresh token 轮换续期、一键签到与定时签到、按账号并发排队与限流冷却、账号 JSON 备份导入。前台服务加多级保活维持后台运行，服务监听 0.0.0.0 局域网可用。分发形式为 APK 安装包，也可自行编译；README 免责声明指出使用存在账号限制风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口：/v1/chat/completions（流式/非流式/工具调用）、/v1/models、/healthz
- 多账号管理：自动换号、积分临期优先、refresh token 轮换续期
- 一键签到全部账号与每日定时签到
- 前台服务+进程外保活闹钟，局域网 0.0.0.0 监听

## 适用场景

- 让支持 OpenAI 协议的客户端直接消耗 Trae 账号额度聊天
- 在多个 Trae 账号间自动切换以维持服务可用
- 局域网内其他设备连接手机上的本地 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 把你的 **Trae（国内版 trae.cn）账号额度**，变成手机本地一个标准的 **OpenAI 兼容 API**。
> L11: 一个跑在 Android 手机上的本地 API 网关。启动后，你手机/电脑上的其它 App（Chatbox、
> L26: - **OpenAI 兼容**：`/v1/chat/completions`（流式 SSE / 非流式 JSON / 工具调用）、`/v1/models`、`/healthz`

## 星数曲线

```mermaid
xychart-beta
    title "jiunianyyds/traework2api-android 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 24
    line [16, 17, 19, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-26 16 → 2026-12-25 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `753476149fbd` · [字段定义](../../DATASET.md)*
