# yqing004-boop/magpie-android

⭐ 209 · Java · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yqing004-boop/magpie-android) · [官网](https://www.coolapk.com/feed/74971201?s=NTU4MTYyYTQxOTEwNDdnNmFmMzNlZWF6a1665) · 个人维护 · 中文 README

**安卓上的 magpie AI 网关移植：聚合多家供应商 API 为统一接口**

yetone/magpie 的非官方 Android 移植客户端：通过前台服务在手机上运行 magpie serve 网关，把多家 AI 供应商账号与 API Key 聚合为 OpenAI / Anthropic / Gemini 兼容接口，默认地址 127.0.0.1:3425/v1，无需 Root 或 Termux。App 提供原生绘制的概览、用量、账号、路由四页管理与局域网共享；内核可在 App 内更新（含 SHA-256 校验与回滚）。仅提供 Android arm64 包，最低 Android 7.0；不含 API 额度，模型费用由用户自己的供应商账号承担。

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

- 聚合多家供应商账号与 API Key，对外提供 OpenAI / Anthropic / Gemini 兼容 API
- 无需 Root、Magisk、Termux，前台服务托管网关并自动退避重启
- 原生主界面查看用量、账号、路由与请求明细，另保留完整 Web UI
- App 内更新内核：断点续传、SHA-256 校验、运行前验证与回滚

## 适用场景

- 在手机上给 AI 客户端提供本地 OpenAI 兼容网关
- 同一 Wi-Fi 下向其他手机或电脑共享网关服务
- 统一管理多个供应商账号的用量、路由与费用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L79: Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。
> L94: 如果你在找 **AI 中转站**（也写 AI中转站，常被叫作 AI API 中转站、AI 代理、API 聚合网关、OpenAI 中转、Claude 中转、LLM API 网关），它一般指的是把多个模型供应商的账号 / API Ke
> L100: - 对外提供 OpenAI / Anthropic / Gemini 兼容的 API，默认地址 `http://127.0.0.1:3425/v1`，同一 Wi-Fi 下其他设备也能连；

## 星数曲线

```mermaid
xychart-beta
    title "yqing004-boop/magpie-android 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39 --> 219
    line [54, 62, 67, 68, 71, 75, 83, 87, 96, 111, 116, 122, 128, 134, 137, 139, 146, 150, 158, 161, 169, 176, 180, 190, 194, 199, 204]
```

2026-11-25 54 → 2026-12-24 204（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5d34b6af6be2` · [字段定义](../../DATASET.md)*
