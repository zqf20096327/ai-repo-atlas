# yqing004-boop/magpie-android

⭐ 265 · Java · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**在 Android 手机上运行 magpie 本地 AI 网关，聚合多家供应商 API**

magpie（yetone/magpie）的非官方 Android 移植客户端：通过前台服务在手机应用私有目录运行 magpie serve，把多个 AI 供应商的账号与 API Key 聚合到一个地址，对外暴露 OpenAI / Anthropic / Gemini 兼容端点（默认 127.0.0.1:3425/v1）。无需 Root、Magisk 或 Termux；提供原生界面查看用量、账号、路由，支持局域网共享、App 内核更新（SHA-256 校验与回滚）与远程看板模式。要求 Android 7.0+，仅支持 arm64-v8a；不提供 API 额度，费用由用户自己的供应商账号承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商账号/API Key 聚合，OpenAI / Anthropic / Gemini 兼容端点
- 无需 Root/Magisk/Termux，前台服务托管网关，支持局域网共享
- App 内下载、校验并回滚 arm64 内核，内核更新不需重装 APK
- 远程看板模式：只读查看电脑/NAS/服务器上部署的 magpie

## 适用场景

- 给手机上的 AI 客户端提供本地 OpenAI 兼容网关
- 在同一 Wi-Fi 下给其他设备共享网关服务
- 统一查看多家供应商的用量、费用与路由
- 远程只读查看已部署 magpie 的设备数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Magpie for Android 是 magpie 的安卓 / Android 手机版非官方移植客户端（magpie app / magpie apk）**：把 magpie gateway 本地 AI 网关装进手机，也
> L139: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L141: 这个仓库做的是 **Android 版 App**：前台服务直接在手机应用私有目录运行 `magpie serve`。

## 星数曲线

```mermaid
xychart-beta
    title "yqing004-boop/magpie-android 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 277
    line [96, 111, 116, 122, 128, 134, 137, 139, 146, 150, 158, 161, 169, 176, 180, 190, 194, 199, 204, 209, 221, 229, 240, 251, 257, 261, 261]
```

2026-12-04 96 → 2027-01-02 261（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4ae76deba2f` · [字段定义](../../DATASET.md)*
