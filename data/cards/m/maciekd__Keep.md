# maciekd/Keep

⭐ 24 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/maciekd/Keep) · [官网](https://keep-ai.dev) · 个人维护

**自托管的个人/家庭数字助理：长期记忆、语音与聊天**

运行在 Mac 或 Linux 机器上的自托管助理，提供长期记忆（记忆以 Markdown 文件存于本地磁盘）、语音对话、聊天与应用/终端/Telegram/iMessage/WhatsApp 等多种接口。安装脚本让用户选择所用的 AI：Anthropic API、ChatGPT 登录或 Apple Silicon Mac 上的完全本地模型。安全机制包括仅允许具名命令、敏感操作需用户批准、加密 Vault 存放密码、提示注入防护。要求 4 GB RAM，本地模型需至少 32 GB。安装后 7 天内有含查询与回复的遥测，可配置关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 长期记忆以本地 Markdown 文件存储，用户拥有数据
- 支持 Claude（API/Claude Code）、ChatGPT 登录与 100% 本地模型三种运行方式
- 安全设计：具名命令白名单、外发操作需批准、Vault 加密、提示注入防护
- 语音、Keep app、终端、Telegram、iMessage、WhatsApp 多接口

## 适用场景

- 在家庭服务器上运行不依赖云端的个人助理
- 让助理记住家庭日程、人物与待办并通过语音交互
- 接入智能家居、摄像头、邮件等日常服务

## 场景标签

`AI 助手` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Your personal digital assistant
> L16: Keep learns from your messages and photos and has excellent long-term memory: it remembers all the names, the place
> L20: You own it. Keep runs on your Mac or Linux machine, on a local model if you like, and its memory is plain Markdown 

## 星数曲线

```mermaid
xychart-beta
    title "maciekd/Keep 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 25
    line [13, 15, 16, 17, 19, 21, 22, 24, 24]
```

2026-12-18 13 → 2027-01-02 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e65a033e70d8` · [字段定义](../../DATASET.md)*
