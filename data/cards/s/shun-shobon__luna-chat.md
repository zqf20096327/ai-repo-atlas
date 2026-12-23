# shun-shobon/luna-chat

⭐ 33 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/shun-shobon/luna-chat) · 个人维护

**Discord 常驻的自助排程个人 AI Agent，含记忆与定时任务**

以 Discord Bot 形式常驻的自律型个人 AI Agent，通过 ChatGPT 订阅账号作为模型，执行器使用 pi。提供会话（频道/DM/临时会话）、工具执行（shell、文件、Web 搜索、图像生成）、日次/长期记忆整理、心跳随机自启、cron.toml 定时任务、关键词触发日程、后台任务、本地 HTTP API、Home Assistant 联动、语音频道（speech.cpp 语音识别与 TTS）与 Linux 专属的桌面/Chrome 操作。每个部署对应一个 Bot、一个工作区、一个 ChatGPT 账号；README 明确声明运行者拥有宿主权限且对输入方无隔离，要求置于可信环境。支持 Docker（GHCR 镜像）与 native（mise）两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 心跳与 cron/关键词触发相结合的自主调度机制
- 会话摘要写入日次记忆，每日整理 MEMORY.md 与工作区
- 可接入 Home Assistant，按实体状态变化自动启动并可作为 Assist 会话 Agent
- 语音频道：speech.cpp 转写/朗读，支持插话打断

## 适用场景

- 在个人 Discord 服务器里拥有一个可对话、可代办调查与制作的常驻 Agent
- 结合 Home Assistant 按家中设备状态自动执行动作
- 定时跑日报、周整理等自动化任务
- 用浏览器远程查看并协助 Agent 的桌面操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Lunaは、Discordに常駐して会話し、自分でスケジュールを回して動く個人用のAIエージェントです。ChatGPTのサブスクリプションでモデルを使い、エージェントの実行には pi を使います。1つの配置につき、1つのDiscor
> L21: - **会話**：常設チャンネル、メンションで始まる一時セッション、DMで会話します。同じ会話の投稿をまとめて受け取り、返信・リアクション・ファイル添付で応えます。
> L31: - **ボイスチャンネル**：Discordのボイスチャンネルにエージェントが自分で入り、人の発話を音声認識で聞き取って会話します。返事は文字で返すモードと、声で返すモードがあります。声のモードでは速いモデルがエージェントとして喋

## 星数曲线

```mermaid
xychart-beta
    title "shun-shobon/luna-chat 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-10", "2026-12-23"]
    y-axis "stars" 31 --> 34
    line [33, 32, 33, 33]
```

2026-11-24 33 → 2026-12-23 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9a7e7c211a9a` · [字段定义](../../DATASET.md)*
