# jiunianyyds/traework2api-android

⭐ 23 · Kotlin · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jiunianyyds/traework2api-android) · 个人维护 · 中文 README

**把 Trae 国服账号额度转成本地 OpenAI 兼容 API 的 Android 网关**

一个运行在 Android 手机上的本地 API 网关（Kotlin 原生实现），提供 /v1/chat/completions（流式/非流式/工具调用）与 /v1/models 等 OpenAI 兼容端点，供 Chatbox、沉浸式翻译、Cherry Studio 等客户端连接，消耗用户自己的 Trae 国服账号额度。机制上支持多账号保存与自动换号、积分监测与临期优先切换、refresh token 到期前自动续期、按账号并发排队、token 用量归一与账号备份导出导入。限制：免责声明仅供个人学习研究，账号存在被限制风险，不保证随上游协议变更长期可用，国际服登录入口已关闭。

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

- OpenAI 兼容端点：/v1/chat/completions（SSE 流式/JSON/工具调用）、/v1/models、/healthz
- 多账号管理与自动换号：按积分阈值/临期优先切换，token 失效或限流时重试
- refresh token 到期前 7 天自动续期，网关后台巡检带退避策略
- 前台服务加进程外闹钟保活，局域网 0.0.0.0 监听供同 WiFi 设备使用

## 适用场景

- 让手机/电脑上的 OpenAI 兼容客户端走自己的 Trae 账号额度聊天
- 多账号轮换以避免单账号限流或额度耗尽
- 同一 WiFi 下的设备共享手机上的本地 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: 一个跑在 Android 手机上的本地 API 网关。启动后，你手机/电脑上的其它 App（Chatbox、
> L26: - **OpenAI 兼容**：`/v1/chat/completions`（流式 SSE / 非流式 JSON / 工具调用）、`/v1/models`、`/healthz`
> L3: > 把你的 **Trae（国内版 trae.cn）账号额度**，变成手机本地一个标准的 **OpenAI 兼容 API**。

## 星数曲线

```mermaid
xychart-beta
    title "jiunianyyds/traework2api-android 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28"]
    y-axis "stars" 16 --> 24
    line [17, 19, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-29 17 → 2026-12-28 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fd08e166bed2` · [字段定义](../../DATASET.md)*
