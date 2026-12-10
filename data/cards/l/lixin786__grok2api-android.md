# lixin786/grok2api-android

⭐ 10 · Kotlin · MIT · 推送 2026-09-18 · [GitHub](https://github.com/lixin786/grok2api-android) · 个人维护 · 中文 README

**手机上跑通 Grok 号池注册调度与兼容网关的 Android App**

纯 Kotlin 原生 Android 应用，将 Grok 账号获取与管理整合为本地全流程：WebView 自动注册产号（临时邮箱、验证码、Turnstile、设备流授权）、号池轮询调度与七类失败分级冷却、体检与降智探测，并对外提供 OpenAI Chat/Responses 与 Anthropic Messages 三协议兼容网关。无需 Python/Docker，APK 直接安装或 Gradle 构建，通过 adb forward 暴露本机端口供 PC 客户端接入。README 声明调用非官方通道，存在违反 xAI 服务条款的风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebView 全自动注册产号（五种邮箱源、Turnstile 真触摸点击、失败补登）
- 号池轮询 + 失败分类冷却 + 两级体检与降智探测
- OpenAI Chat / Responses / Anthropic Messages 三协议流式与非流式网关
- 凭据 AES-GCM 加密，GitHub Actions CI 与 JVM 单测

## 适用场景

- 在手机上自动注册并维护一批 Grok 账号池
- 给 Cherry Studio、Claude Code 等客户端提供本地 OpenAI 兼容接口
- 已有凭据的批量导入与统一调度管理
- PC 自动化脚本通过 /v0/admin 端点推号与上报失败

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **手机上一个 App 跑通 Grok 号池全流程**：WebView 自动注册产号 → 号池轮询调度 → OpenAI / Anthropic 兼容网关。
> L44: - 🔌 **三协议兼容** — OpenAI Chat (`/v1/chat/completions`)、Anthropic Messages (`/v1/messages`)、OpenAI Responses (`/v1/res

## 星数曲线

```mermaid
xychart-beta
    title "lixin786/grok2api-android 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-09", "2026-12-10"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-10-18 7 → 2026-12-10 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2fc0fc9e83b2` · [字段定义](../../DATASET.md)*
