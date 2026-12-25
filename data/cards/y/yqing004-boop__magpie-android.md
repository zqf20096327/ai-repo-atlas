# yqing004-boop/magpie-android

⭐ 209 · Java · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**在安卓手机上运行的多供应商 AI 网关客户端**

yetone/magpie 的非官方 Android 移植：通过前台服务在手机应用私有目录运行 magpie 网关内核，把多家 AI 供应商的账号和 API Key 聚合到一个 OpenAI / Anthropic / Gemini 兼容接口（默认端口 3425），无需 Root、Magisk 或 Termux。提供原生绘制的概览/用量/账号/路由四页看板、局域网共享、App 内内核更新（断点续传、SHA-256 校验、回滚），以及只读查看远端 magpie 数据的看板模式。仅提供 Android arm64 包，最低 Android 7.0；不提供 API 额度，费用由用户自有供应商账号承担。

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

- 聚合多家供应商账号与 API Key，提供 OpenAI / Anthropic / Gemini 兼容 API
- 无需 Root，前台服务托管网关，异常退出退避重启
- 原生界面查看用量、账号额度、路由决策与请求明细
- App 内更新内核：断点续传、SHA-256 校验与备份回滚

## 适用场景

- 给手机上的 AI 客户端提供本地 OpenAI 兼容网关
- 在同一 Wi-Fi 下给其他手机或电脑共享网关服务
- 在手机上统一管理多个供应商账号、路由和用量
- 用看板模式只读查看电脑或服务器上已部署 magpie 的数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Magpie for Android 是 magpie 的安卓 / Android 手机版非官方移植客户端（magpie app / magpie apk）**：把 magpie gateway 本地 AI 网关装进手机，也
> L79: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L81: 这个仓库做的是 **Android 版 App**：前台服务直接在手机应用私有目录运行 `magpie serve`。

## 星数曲线

```mermaid
xychart-beta
    title "yqing004-boop/magpie-android 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 48 --> 223
    line [62, 67, 68, 71, 75, 83, 87, 96, 111, 116, 122, 128, 134, 137, 139, 146, 150, 158, 161, 169, 176, 180, 190, 194, 199, 204, 209]
```

2026-11-26 62 → 2026-12-25 209（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `210596922408` · [字段定义](../../DATASET.md)*
