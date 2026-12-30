# Gusion1017/WeChat-ChatBot-Mac

⭐ 14 · Swift · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Gusion1017/WeChat-ChatBot-Mac) · [官网](https://github.com/Gusion1017/WeChat-ChatBot-Mac/releases/latest) · 个人维护 · 中文 README

**macOS 微信 AI 聊天机器人：自动回复、记忆与语音识图**

运行在 macOS 上的原生微信 AI 聊天机器人，通过 Hook 修改微信客户端实现消息捕获与发送：私聊/群聊自动回复（@、关键词、拍一拍、引用触发），按会话配置人格、通道与模型；每会话一张记忆卡自动提取事实/待办，支持全局共享记忆；本地语音转写加 Qwen3-TTS 回复、识图与朋友圈 AI 互动。要求 Apple Silicon 与 macOS 26+，微信版本需在兼容表内，改签名存在账号风险，仅限个人测试账号使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊多种触发方式与会话级黑白名单、冷却、限流、工作时段
- 每会话记忆卡自动提取事实/决策/待办，支持全局共享与导出
- 本地语音转写 + Qwen3-TTS 语音回复与识图理解
- 朋友圈读取/发布/评论及可选 AI 自动互动

## 适用场景

- 在个人微信上自动回复私聊与群聊消息
- 让机器人记住聊天中的事实与待办
- 自动处理朋友圈点赞评论互动

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L8: macOS 原生微信 AI 聊天机器人：接入 DeepSeek / OpenAI，支持拟人化回复、长期记忆、语音与识图。
> L25: - **模型与人格**：DeepSeek、OpenAI 兼容端点；按会话选择人格、通道与模型，温度按通道配置。
> L46: 环境：Apple Silicon、macOS 26+；微信默认位于 `/Applications/WeChat.app` 且当前用户可写。

## 星数曲线

```mermaid
xychart-beta
    title "Gusion1017/WeChat-ChatBot-Mac 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bf605fab4e94` · [字段定义](../../DATASET.md)*
