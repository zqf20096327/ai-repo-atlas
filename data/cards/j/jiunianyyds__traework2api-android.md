# jiunianyyds/traework2api-android

⭐ 25 · Kotlin · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jiunianyyds/traework2api-android) · 个人维护 · 中文 README

**把 Trae 国服账号额度变成手机本地 OpenAI 兼容 API 的 Android 网关**

纯 Kotlin 原生 Android 应用，启动本地 HTTP 服务（127.0.0.1:8787），将 Trae 国内版账号额度转换为 OpenAI 兼容 API，供 Chatbox、沉浸式翻译、Cherry Studio 等客户端连接，无需 Python、Docker 或电脑。支持多账号管理与自动换号、积分临期优先调度、token 自动续期、全账号定时签到、按账号并发排队与限流冷却。通过 GitHub Releases 分发 APK，或以 JDK 17+ 与 Android SDK 自行编译。README 声明仅限个人学习研究使用，与 Trae 官方无关。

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

- 提供 /v1/chat/completions（流式/非流式/工具调用）与 /v1/models、/healthz 端点
- 多账号管理与按积分临期优先的自动换号、积分到期统计
- refresh token 到期前 7 天自动续期与后台巡检
- 局域网监听 0.0.0.0，同一 WiFi 设备可连接

## 适用场景

- 在手机上把 Trae 账号额度当作本地 OpenAI 兼容接口给其它客户端调用
- 管理多个 Trae 国服账号并自动切换以用掉临期积分
- 让同一 WiFi 下的电脑客户端接入手机上的本地 API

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
    x-axis ["2026-12-03", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 25
    line [19, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-12-03 19 → 2027-01-02 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4557df52d39a` · [字段定义](../../DATASET.md)*
