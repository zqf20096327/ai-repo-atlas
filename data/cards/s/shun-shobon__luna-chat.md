# shun-shobon/luna-chat

⭐ 33 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shun-shobon/luna-chat) · 个人维护

**Discord 常驻的个人自治 AI 代理：会话、记忆、定时与事件驱动**

以 Discord Bot 形式常驻的个人 AI 代理：支持常设频道/DM/临时会话、日次记忆整理与长期记忆文件、随机心跳、cron 定时任务、基于触发器（帖子/反应/语音频道/家庭设备变化）的日程、多工作代理协作、本地 HTTP API、只读仪表盘与语音频道（经 speech.cpp 服务器做识别与朗读）。模型通过 ChatGPT 订阅账号登录使用，可选经 Claude Code CLI / Antigravity CLI 使用 Claude 与 Gemini 模型。README 明确提示安全风险：代理以宿主权限无确认执行 shell 与文件操作，不可部署于不可信输入环境。支持 Docker 与 native（mise）部署。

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

- 心跳、cron、触发器三类自主运行机制（AGENDA.md/cron.toml/triggers.toml）
- 会话摘要写入日次记忆并每日整理 MEMORY.md 与工作区
- 语音频道接入：speech.cpp 识别/朗读，支持打断与附和
- Home Assistant 集成与桌面/Chrome 常驻（Linux）

## 适用场景

- 在 Discord 中拥有一个可持续对话、记住上下文的个人代理
- 通过家庭设备状态变化触发代理的日程与提醒
- 让代理在语音频道里听人说话并以文字或语音回应

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Lunaは、Discordに常駐して会話し、自分でスケジュールを回して動く個人用のAIエージェントです。ChatGPTのサブスクリプションでモデルを使い、エージェントの実行には pi を使います。1つの配置につき、1つのDiscor
> L21: - **会話**：常設チャンネル、メンションで始まる一時セッション、DMで会話します。同じ会話の投稿をまとめて受け取り、返信・リアクション・ファイル添付で応えます。更新や再起動の後も、開いていた会話を続きから再開します。
> L38: - ChatGPTのサブスクリプション（ChatGPTのアカウントでログインして使います）

## 星数曲线

```mermaid
xychart-beta
    title "shun-shobon/luna-chat 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-03 32 → 2027-01-02 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6327afa8a506` · [字段定义](../../DATASET.md)*
