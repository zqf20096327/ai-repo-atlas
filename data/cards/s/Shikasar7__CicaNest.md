# Shikasar7/CicaNest

⭐ 27 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Shikasar7/CicaNest) · 个人维护 · 中文 README

**自托管的桌面 AI 伙伴与多平台群聊 bot 控制台**

自托管的 AI 伙伴系统：本机运行后台，提供桌面聊天窗口、桌宠、3D 小窝、表情包与网页控制台，支持 QQ（OneBot/NapCat 或官方机器人）、Discord、Telegram、Slack、企业微信接入，也可不接平台单独使用。伙伴的人设、记忆由用户编写，可互相组群接话；能调用工具做查资料、写文件、设提醒、定时任务，命令默认在 Docker 容器内运行。安装包未签名，Windows 桌面端提供「电脑上做事」，Mac/Linux 服务端通过 uv 运行，另有 Docker 部署路径。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面伙伴：桌宠、3D 小窝、桌面群与表情包
- 接入 QQ/Discord/Telegram/Slack/企业微信作为群聊 bot
- 工具调用查资料、写文件、定时任务，命令在 Docker 容器内执行
- 统一网页控制台管理人设、模型、平台接入与用量

## 适用场景

- 在本机自托管一个有日程和记忆的 AI 伙伴
- 让 bot 加入 QQ/Discord 群，按场合回复和带活动
- 通过网页控制台集中管理多个伙伴和平台账号
- 让伙伴代为查资料、写文件、设提醒

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: CicaNest：给你的 AI 伙伴一个窝。陪你聊天，替你做事，也能去群里说话
> L34: **替你做事**：查资料、写文件、设提醒、定时任务，每一步都看得到。命令默认在她自己的 Docker 容器里跑。要她直接读写你的文件，不用一个个发给她：在聊天页的「文件」里把文件夹共享给她，只能看或能改，改之前留一份旧版本。装了 
> L138: 模型支持 OpenAI 兼容接口（Chat Completions、Responses）、Anthropic、Gemini（Gemini API 和 Vertex AI），以及 ChatGPT 的 Codex 订阅。每个 bot

## 星数曲线

```mermaid
xychart-beta
    title "Shikasar7/CicaNest 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-16", "2026-12-28"]
    y-axis "stars" 21 --> 28
    line [22, 24, 26, 27, 27]
```

2026-11-29 22 → 2026-12-28 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `70577eaea2ae` · [字段定义](../../DATASET.md)*
