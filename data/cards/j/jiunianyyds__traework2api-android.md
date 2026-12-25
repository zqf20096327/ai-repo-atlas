# jiunianyyds/traework2api-android

⭐ 23 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jiunianyyds/traework2api-android) · 个人维护 · 中文 README

**把 Trae 国服账号额度转为手机本地 OpenAI 兼容 API 的安卓网关**

运行在 Android 手机上的本地 API 网关，纯 Kotlin 原生实现，把 Trae（trae.cn）账号额度包装成本地 OpenAI 兼容接口，供 Chatbox、沉浸式翻译、Cherry Studio 等支持 OpenAI 协议的客户端调用。支持多账号管理、token 自动续期、按积分阈值自动换号与临期优先切换、每 30 秒积分监测、一键/定时签到、并发排队、账号 JSON 备份导入导出、局域网监听与多种保活机制。通过 GitHub Releases 提供安装包，也提供源码编译脚本。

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

- OpenAI 兼容端点：/v1/chat/completions（流式/非流式/工具调用）、/v1/models、/healthz
- 多账号管理与自动换号：token 失效/限流自动切换，优先消耗临期积分
- refresh token 轮换续期、一键全部签到与每日定时签到
- 前台服务+看门狗+进程外保活闹钟等多重保活，监听 0.0.0.0 局域网可用

## 适用场景

- 在手机上把自己的 Trae 账号额度提供给本机或同 WiFi 的 OpenAI 兼容客户端使用
- 管理多个 Trae 账号并在额度不足或临期时自动切换
- 备份/迁移账号到新手机而不重新登录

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `3f54b1dd9af6` · [字段定义](../../DATASET.md)*
