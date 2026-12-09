# Ayuilos/Miffan

⭐ 318 · Kotlin · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Ayuilos/Miffan) · [官网](https://miffan.ayuilos.me) · 个人维护 · 中文 README

**Android AI 聊天客户端：IM 式对话伙伴并可远程操控电脑**

由 RikkaHub fork 而来的开源 Android LLM 客户端，不内置模型，用户自带 OpenAI 兼容 API、Gemini、Claude、ChatGPT 订阅（Codex 登录）、OpenRouter 或自建 Magpie 网关。以消息应用形态组织对话：一个伙伴一条持续时间线、多问题并行提问、群聊与 @提及协作、记忆可查看可删除。伙伴经 SSH/Tailscale/官方中继连接 Mac/Windows/Linux 电脑，可查看与控制桌面、执行定时任务，支持 Sunshine 高性能低延迟串流与 P2P 直连。重要操作需卡片式审批，可撤销。APK 提供 arm64-v8a 官方构建；源码构建需 JDK 17、Android SDK/NDK、CMake、Node.js、Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IM 式对话：持续时间线、并行提问、群聊与 @提及多伙伴协作
- 伙伴可经 SSH 连接电脑进行桌面控制与定时任务，支持 Sunshine 硬件编码串流与 P2P 直连
- 卡片式权限审批与操作历史撤销，记忆来源可见可删
- 支持 WebDAV/S3 备份，可从 RikkaHub、Chatbox、Cherry Studio 导入数据

## 适用场景

- 在手机上以聊天应用的方式使用自有 API 的多个 AI 伙伴
- 让 AI 伙伴远程操作家里或服务器上的电脑并执行定时任务
- 跨应用划词翻译与浏览器端聊天

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  An Android AI app you talk to like a friend, with partners that team up and can work on your computer.
> L15: Bring the AI service you already use, whether that's an API key for an OpenAI-compatible, Gemini or Claude service,

## 星数曲线

```mermaid
xychart-beta
    title "Ayuilos/Miffan 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09"]
    y-axis "stars" 308 --> 319
    line [309, 310, 311, 313, 314, 316, 317, 316, 317, 318, 318]
```

2026-11-10 309 → 2026-12-09 318（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c9e7a2a3fa61` · [字段定义](../../DATASET.md)*
