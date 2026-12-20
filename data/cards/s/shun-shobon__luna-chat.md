# shun-shobon/luna-chat

⭐ 33 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/shun-shobon/luna-chat) · 个人维护

**Discord 常驻的个人自律 AI agent：会话、记忆、定时任务一体化**

在 Discord 上常驻的个人用 AI agent：支持常设频道/DM/提及会话、会话摘要写入日次与长期记忆、心跳按清单推进事项、cron 定时任务、关键词触发计划与后台任务。模型经 ChatGPT 订阅账号登录使用，Claude 与 Gemini 模型分别通过 Claude Code CLI 与 Antigravity CLI 接入。可对接 Home Assistant、语音频道（sherpa-onnx 本地识别加 TTS 朗读）与浏览器可视的专用桌面。README 以独立章节声明：运行用户拥有免密 sudo，外部输入可触发文件读写、任意命令等操作，不应置于不可信输入环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话、日次/长期记忆整理、心跳与 cron 定时任务在同一工作空间运行
- 经 ChatGPT 订阅账号登录使用模型，另有 Claude Code 与 Antigravity CLI 两条可选模型通道
- 语音频道：sherpa-onnx 本地语音识别，TTS 朗读时支持相续与打断
- 对接 Home Assistant 实体读取与操作，可作 HA Assist 会话 agent

## 适用场景

- 在 Discord 上维护一个常驻的个人助理 agent
- 让 agent 定时巡检、按关键词触发动作、托管后台调查任务
- 通过 Home Assistant 事件驱动 agent 响应家中设备状态变化

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Lunaは、Discordに常駐して会話し、自分でスケジュールを回して動く個人用のAIエージェントです。ChatGPTのサブスクリプションでモデルを使い、エージェントの実行には pi を使います。1つの配置につき、1つのDiscor
> L21: - **会話**：常設チャンネル、メンションで始まる一時セッション、DMで会話します。同じ会話の投稿をまとめて受け取り、返信・リアクション・ファイル添付で応えます。
> L31: - **ボイスチャンネル**：Discordのボイスチャンネルにエージェントが自分で入り、人の発話をローカルの音声認識（sherpa-onnx）で聞き取って会話します。返事は文字で返すモードと、声で返すモードがあります。声のモード

## 星数曲线

```mermaid
xychart-beta
    title "shun-shobon/luna-chat 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-03", "2026-12-10", "2026-12-20"]
    y-axis "stars" 30 --> 34
    line [31, 33, 32, 33, 33]
```

2026-11-21 31 → 2026-12-20 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0bfa7b5e63bf` · [字段定义](../../DATASET.md)*
