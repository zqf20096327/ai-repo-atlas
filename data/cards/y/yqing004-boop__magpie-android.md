# yqing004-boop/magpie-android

⭐ 128 · Java · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**非官方 Android 客户端：手机免 Root 运行 magpie 本地 AI 网关**

把 yetone/magpie 本地 AI 网关移植到 Android 的非官方运行壳：前台服务在应用私有目录运行 magpie serve，提供 OpenAI/Anthropic/Gemini 兼容的本地网关地址（默认 127.0.0.1:3425）。原生界面四个标签页读取网关 HTTP 接口，展示用量、账号、路由与请求明细；支持 App 内更新内核（断点续传、SHA-256 校验、回滚）、局域网共享与 DNS 代理适配。提供完整版/内置 bun 版/壳包三种 APK；内核与上游版权归 yetone，外壳独立发布，需 Android 7.0+ arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前台服务托管 magpie 网关，无需 Root/Magisk/Termux
- 原生主界面展示用量、账号、路由与请求上下文明细
- App 内更新内核：断点续传、SHA-256 校验、回滚，无需重装 APK
- 局域网共享 Base URL 与网关密钥，供同 Wi-Fi 其他设备接入

## 适用场景

- 在手机上管理 magpie 的供应商、账号、模型与路由
- 给手机上的 AI 客户端提供本地 OpenAI 兼容网关
- 同一 Wi-Fi 下给其他手机或电脑提供网关服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Magpie for Android：在手机上运行 magpie AI 网关
> L55: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L57: 这个仓库做的是 **Android 运行壳**：前台服务直接在手机应用私有目录运行 `magpie serve`。

## 星数曲线

```mermaid
xychart-beta
    title "yqing004-boop/magpie-android 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 133
    line [10, 16, 18, 20, 22, 27, 28, 30, 34, 39, 47, 50, 54, 62, 67, 68, 71, 75, 83, 87, 96, 111, 116, 122, 122]
```

2026-11-10 10 → 2026-12-08 122（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bdc159643a1c` · [字段定义](../../DATASET.md)*
