# Tricolor-XH/Ohwhale_ale

⭐ 4 · Kotlin · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Tricolor-XH/Ohwhale_ale) · 个人维护 · 中文 README

**Android 第三方 LLM 聊天客户端：自带 API Key 接多家服务商**

Android 原生（Kotlin/Jetpack Compose）的 LLM 聊天客户端，BYOK 模式：用户自行申请 API Key，内置 DeepSeek、硅基流动、火山方舟、OpenRouter、Ollama 等服务商并支持自定义添加，每个服务商独立保存端点与 Key。提供流式输出、思考过程折叠、联网搜索、回答重新生成与历史切换，界面显示余额、token 用量、缓存命中率与峰谷价。数据仅存本机，无统计埋点。需 JDK 17 与 Android SDK 35 自行编译生成 APK，未提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 DeepSeek/硅基流动/火山方舟/OpenRouter/Ollama 多服务商，支持自定义端点与 Key 独立存储
- 流式输出、思考过程折叠、联网搜索、回答重新生成与多版本切换
- 费用面板：余额、token 用量、缓存命中率、峰谷价
- 数据仅存本机，无统计埋点与第三方 SDK

## 适用场景

- 用自己的 API Key 在手机上使用 DeepSeek 等模型
- 在多个 LLM 服务商之间切换并分端点管理 Key
- 配合本地 Ollama 在 Android 端与本地模型对话
- 查看各服务商的 token 花费与缓存命中情况

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个 Android 上的第三方 LLM 聊天客户端。用自己申请的 API Key，接哪家都行，和任何官方 App 都没有关系。
> L9: 服务商不止 DeepSeek。硅基流动、火山方舟、OpenRouter、本地 Ollama 都内置了，也能自己加。每个服务商单独存端点和 Key，来回切不会互相覆盖。地址填好点一下，就能把它支持的模型列表拉下来。
> L15: JDK 17 加 Android SDK 35，`./gradlew assembleRelease`，产物在 `app/build/outputs/apk/release`。

## 星数曲线

```mermaid
xychart-beta
    title "Tricolor-XH/Ohwhale_ale 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `16994567dcf9` · [字段定义](../../DATASET.md)*
