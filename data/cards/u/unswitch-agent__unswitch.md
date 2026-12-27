# unswitch-agent/unswitch

⭐ 27 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/unswitch-agent/unswitch) · [官网](https://www.unswitch.com) · 个人维护

**本地优先的个人 AI 助手，带沙箱安全与人工审批**

运行在用户自己电脑上的开源个人助手：可接入本地离线模型或多家云端 AI 服务，连接 Gmail、Slack、Notion 等日常应用与自定义 MCP 服务器，跨会话记住上下文，支持本地离线语音（Whisper 转写与 Kokoro TTS）。安全机制包括操作系统级沙箱进程、Gondolin Linux VM 内执行代码、AES-256-GCM 加密密钥库，以及对外发或破坏性操作默认先询问的审批卡片。提供 macOS/Linux/Windows 预编译安装器，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个零代码 Markdown Skills 与代码级 Plugins
- 本地离线语音：Whisper 转写 + Kokoro-82M 语音合成
- OS 级沙箱执行与人工审批（human-in-the-loop）工作流
- 支持 Tailscale 配对实现手机等设备远程访问

## 适用场景

- 在本地私密管理邮件、日程、笔记与待办事项
- 通过演示屏幕操作让助手完成电脑上的任务
- 在离线或网络受限环境中使用语音助手
- 接入自己的 MCP 服务器扩展助手能力

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: An open-source, minimalistic, local-first experimental personal assistant designed to run on your own computer, be e
> L5: Unswitch connects to your choice of local offline models or cloud AI providers, integrates with everyday apps (Gmail

## 星数曲线

```mermaid
xychart-beta
    title "unswitch-agent/unswitch 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 29
    line [4, 6, 8, 12, 15, 16, 17, 27]
```

2026-12-13 4 → 2026-12-27 27（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c3edc359dfd6` · [字段定义](../../DATASET.md)*
