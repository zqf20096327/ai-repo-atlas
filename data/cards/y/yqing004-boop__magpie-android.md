# yqing004-boop/magpie-android

⭐ 122 · Java · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**在安卓手机上运行 magpie 本地 AI 网关的非官方客户端**

非官方 Android 移植，将 yetone/magpie 本地 AI 网关运行于安卓手机：前台服务在应用私有目录运行 magpie serve，无需 Root/Magisk/Termux。提供原生 Material 3 界面（不套 WebView）查看用量、账号、路由，支持 App 内更新 arm64 内核（SHA-256 校验、断点续传、回滚）、局域网共享网关地址。仅提供 Android 7.0+ 的 arm64 APK；上游核心与 Web UI 版权归原作者所有，采用 MIT License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 前台服务在手机私有目录运行 magpie serve，默认 API 地址 127.0.0.1:3425/v1
- 原生绘制的概览/用量/账号/路由四标签界面，读取 magpie HTTP 接口
- App 内更新内核：断点续传、SHA-256 校验、回滚，无需重装 APK
- 局域网共享 Base URL 与网关密钥，供同 Wi-Fi 下其他设备调用

## 适用场景

- 在手机上管理 magpie 的供应商、账号、模型与路由
- 给手机上的 AI 客户端提供本地 OpenAI 兼容网关
- 同一 Wi-Fi 下给其他手机或电脑提供网关服务
- 上游更新内核时无需重新下载整个 APK

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L38: 这个仓库做的是 **Android 运行壳**：前台服务直接在手机应用私有目录运行 `magpie serve`。

## 星数曲线

```mermaid
xychart-beta
    title "yqing004-boop/magpie-android 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 133
    line [10, 16, 18, 20, 22, 27, 28, 30, 34, 39, 47, 50, 54, 62, 67, 68, 71, 75, 83, 87, 96, 111, 116, 122]
```

2026-11-10 10 → 2026-12-07 122（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4a5161a9fd8f` · [字段定义](../../DATASET.md)*
