# YuanYeYouTao/Yuki

⭐ 30 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/YuanYeYouTao/Yuki) · 组织维护 · 中文 README

**自托管的社会化 AI Agent，接入 QQ/Telegram/飞书长期陪伴对话**

Yuki 是一个开源、自托管的多平台 AI Agent 运行体：接入 QQ、Telegram、飞书/Lark 与个人客户端参与群聊和私聊，提供长期记忆管理（可记住、纠正、撤回记忆条目）、多模态输入输出、常驻 Linux 沙箱环境（终端/浏览器/桌面三档内存档位）、可恢复的长任务与定时任务，并经授权后可通过本机连接器操作用户电脑。部署方式为 Docker 安装器或 Yuki Desktop 本机部署，配对码连接桌面端。README 附 SWE-bench Lite 与 Terminal-Bench 2.0 自测报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化人物、记忆与任务，跨平台与模型切换保持同一身份
- 常驻 Linux 沙箱（lite/headless/desktop 三档），支持 gVisor 隔离
- 支持 Chat Completions、Responses、Claude Messages、Gemini 四种模型协议，聊天/记忆/视觉/转写可分别选模型
- Plugin API 9.0 插件扩展与 ACP 外部客户端接入

## 适用场景

- 在 QQ 群或 Telegram 里部署一个长期记得成员偏好的聊天 Agent
- 让它在自己电脑的 Linux 沙箱里写代码、跑定时任务
- 接飞书/Lark 做自托管的多平台 AI 助手

## 场景标签

`聊天机器人` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  一个在真实对话中持续存在的社会化 AI Agent
> L16: Yuki 是一个开源、自托管的 AI Agent。她在 QQ、Telegram、飞书、Lark 和个人客户端里参与对话，记得人、偏好和一起经历过的事；她还有一台自己的 Linux 电脑，可以写代码、运行程序、用浏览器、按时做事。经
> L43: 模型支持 Chat Completions、Responses、Claude Messages 和 Gemini 四种协议。聊天、记忆整理、视觉、语音转写和搜索可以分别选择模型。

## 星数曲线

```mermaid
xychart-beta
    title "YuanYeYouTao/Yuki 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-22", "2026-12-25"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-26 28 → 2026-12-25 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ee17f1e58ac7` · [字段定义](../../DATASET.md)*
