# chenshi723/codnexture

⭐ 15 · HTML · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/chenshi723/codnexture) · [官网](https://chenshi723.github.io/codnexture/) · 个人维护 · 中文 README

**Android 手机免 Root 本地 AI 编程工作站（Codex 客户端）**

面向 Android 8.0+ arm64 设备的原生应用，基于官方 Codex（codex-app-server）与 Termux/Linux 工具链，在手机与平板上提供本地编程工作站：免 Root 直跑 329+ 个工具包（clang、Python、Node.js 等），内置多标签终端与图形对话双形态，支持 Responses API 与 Chat Completions 本地代理双协议。当前为免费内测，需 QQ 群领取激活码；应用闭源，但配套的 16KB 页对齐编译脚本以 Apache-2.0 开源可审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免 Root 原生运行 Termux/Linux 工具链，支持编译与签名 APK
- 基于官方 Codex（codex-app-server），支持 ChatGPT 账号、API Key 与自定义兼容端点
- Responses API 直通与 Chat Completions 双向本地代理，保留工具 Schema 与思考链
- 内置防断连、上下文占比可视与 /compact 压缩治理

## 适用场景

- 在手机或平板上编写代码、运行编译并打包签名 APK
- 本地直连 OpenAI 或自建兼容端点进行 AI 编程，数据留在本机
- 平板分屏工作台上并行对话、终端与 Git Diff 查看

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **面向 Android 8.0+ arm64 的免 Root 纯原生本地 AI 编程工作站：内置官方 Codex（`codex-app-server`）+ 本机 Termux/Linux 工具链 + OpenAI Response
> L34: |**官方 Codex 登录 + 多自定义兼容接口**|基于官方 Codex（`codex-app-server`）并搭载自研 16KB 页对齐静态编译安卓内核（原生兼容 Android 15–17）。支持 ChatGPT 订阅账

## 星数曲线

```mermaid
xychart-beta
    title "chenshi723/codnexture 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 16
    line [3, 4, 6, 9, 11, 12, 15, 15]
```

2026-12-21 3 → 2026-12-31 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3d271d2ee185` · [字段定义](../../DATASET.md)*
