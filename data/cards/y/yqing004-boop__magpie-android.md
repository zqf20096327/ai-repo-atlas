# yqing004-boop/magpie-android

⭐ 261 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**在 Android 手机上本地运行 magpie AI 网关/中转站**

magpie 的非官方 Android 移植：通过前台服务在手机应用私有目录运行 magpie serve，把多家供应商的账号与 API Key 聚合为一个 OpenAI/Anthropic/Gemini 兼容接口，默认地址 127.0.0.1:3425/v1，可开放局域网共享。原生界面直接读 magpie HTTP 接口展示用量、账号、路由与请求明细；支持 App 内下载/校验/回滚 arm64 内核、远程看板模式（只读查看其他设备上的 magpie）。仅支持 arm64-v8a、Android 7.0+，不含 API 额度，费用由用户自己的供应商账号承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机本地运行网关，无需 Root/Magisk/Termux，前台服务托管并退避重启
- OpenAI/Anthropic/Gemini 兼容 API，局域网共享并要求网关密钥
- 原生主界面读取 token/请求/费用/缓存命中与实时路由决策
- App 内内核更新：断点续传、SHA-256 校验、回滚，不需重装 APK

## 适用场景

- 在手机上统一管理多家 AI 供应商账号、密钥与路由
- 给手机或同一 Wi-Fi 下的其他设备提供本地 OpenAI 兼容网关
- 把 App 当远程看板，只读查看电脑/NAS 上 magpie 的用量与余额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Magpie for Android 是 magpie 的安卓 / Android 手机版非官方移植客户端（magpie app / magpie apk）**：把 magpie gateway 本地 AI 网关装进手机，也
> L136: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L138: 这个仓库做的是 **Android 版 App**：前台服务直接在手机应用私有目录运行 `magpie serve`。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c37353716ac7` · [字段定义](../../DATASET.md)*
