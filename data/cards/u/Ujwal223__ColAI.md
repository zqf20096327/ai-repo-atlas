# Ujwal223/ColAI

⭐ 31 · Kotlin · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Ujwal223/ColAI) · 个人维护

**安卓多账号 AI 工作区：隔离运行多个 AI 网站账号**

基于 Mozilla GeckoView 隔离容器（contextId）的 Android 应用，为 ChatGPT、Claude、Gemini、DeepSeek、Grok、Perplexity 等平台提供多账号同时登录，各账号的 cookies、本地存储、缓存按会话严格分区，避免浏览器共享存储导致的反复登录。附带 PIN/生物识别锁、PBKDF2 主恢复密钥、AES-256-GCM 加密备份，以及自定义服务添加与桌面小部件。通过 Google Play、GitHub Releases APK 或源码构建分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GeckoView 隔离容器实现账号级 cookies/存储/缓存分区
- PIN 与生物识别锁、PBKDF2 主恢复密钥、AES-256-GCM 加密备份
- 自定义服务工作室：可添加任意 AI 平台或内部 LLM 端点
- 2x2 快速访问与 4x2 深链小部件

## 适用场景

- 在同一台手机上同时保持工作、个人、研究多个 AI 账号登录
- 为内部 LLM 网页端点添加自定义会话容器
- 对敏感账号加锁并做本地加密备份

## 场景标签

 · 领域:移动工具/AI 客户端

## 证据(README 行号)

> L20: Each account runs inside an isolated **Mozilla GeckoView container** (`contextId`). Cookies, local storage, cache, 
> L46:  Any web tool : Add custom AI platforms or internal LLM endpoints

## 星数曲线

```mermaid
xychart-beta
    title "Ujwal223/ColAI 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 25 --> 32
    line [26, 27, 29, 31, 31]
```

2026-11-23 26 → 2026-12-22 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `38ae95dbdc1e` · [字段定义](../../DATASET.md)*
