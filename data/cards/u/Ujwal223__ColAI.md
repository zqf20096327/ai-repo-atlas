# Ujwal223/ColAI

⭐ 31 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Ujwal223/ColAI) · 个人维护

**安卓多账号 AI 工作区：隔离容器并行运行多家 AI 服务**

开源 Android 应用，通过 Mozilla GeckoView 隔离容器（contextId）为每个账号分区 Cookie、本地存储、缓存与 IndexedDB，使 ChatGPT、Claude、Gemini、DeepSeek、Grok、Perplexity 等服务的多个账号可同时在线，免去反复登录与跨账号数据串扰。附带 PIN/生物识别锁、PBKDF2 主恢复密钥、AES-256-GCM 加密备份，以及一次向最多 5 个模型发送同一提示词的并排对比界面（无需 API key）。通过 Uptodown 或 GitHub Releases APK 安装，也可从源码构建。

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

- GeckoView 隔离容器实现按会话的数据分区与定向清除
- AI Arena 一次提示词并排对比最多 5 个模型，无需 API key
- PIN/生物识别锁、PBKDF2 恢复密钥与 AES-256-GCM 加密备份
- 自定义服务工作室可添加任意 Web AI 平台或内部端点

## 适用场景

- 在同一部手机上同时保持工作与个人的多个 AI 账号登录
- 向多个模型发送同一问题并排比较回答
- 为内部 LLM 端点等自定义 Web 工具创建隔离会话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source Android workspace built to run multiple independent accounts on ChatGPT, Claude, Gemini, DeepSeek, Gr
> L21: Each account runs inside an isolated **Mozilla GeckoView container** (`contextId`). Cookies, local storage, cache, 
> L53:  Side-by-side comparison : Send one prompt to up to 5 top AI models at once

## 星数曲线

```mermaid
xychart-beta
    title "Ujwal223/ColAI 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 25 --> 32
    line [26, 27, 29, 31, 31]
```

2026-11-25 26 → 2026-12-24 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3dd3f821f8cf` · [字段定义](../../DATASET.md)*
