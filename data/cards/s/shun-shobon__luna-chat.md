# shun-shobon/luna-chat

⭐ 33 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/shun-shobon/luna-chat) · 个人维护

**在 Discord 常驻的自律型个人 AI 代理：会话·记忆·心跳·定时任务**

以 Discord Bot 形式常驻的个人 AI 代理，使用 ChatGPT 订阅账号作为模型，通过 pi 运行代理。功能包括常驻频道/DM/提及会话、工具执行（shell、文件、Web 搜索、图像生成）、对话摘要写入日次与长期记忆（MEMORY.md）、随机心跳推进 AGENDA 清单、cron 定时任务与关键词触发的意图计划、后台任务代理、本地 HTTP API、Home Assistant 设备联动、语音频道（sherpa-onnx 本地语音识别 + TTS）、Minecraft Java 版游玩与 Linux 桌面操作。README 强调其不隔离宿主执行权限，需置于可信环境。提供 Docker 镜像与 native（mise/pnpm）两种部署方式。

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

- 会话摘要自动写入日次记忆并每日整理 MEMORY.md 与工作区
- 心跳机制：随机唤醒并从 AGENDA.md 清单推进事项
- 本地 HTTP API 接收事件，支持 one_shot 与会话式执行
- 语音频道本地语音识别（sherpa-onnx）与 VOICEVOX 兼容 TTS

## 适用场景

- 在 Discord 上拥有一个可对话、有长期记忆的个人助理
- 让代理定时巡检并按关键词触发行动（如听到旅行话题后跟进）
- 通过 Home Assistant 监控家中设备状态变化并语音交互
- 让代理以玩家身份进入 Minecraft 服务器游玩

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Lunaは、Discordに常駐して会話し、自分でスケジュールを回して動く個人用のAIエージェントです。ChatGPTのサブスクリプションでモデルを使い、エージェントの実行には pi を使います。1つの配置につき、1つのDiscor
> L21: - **会話**：常設チャンネル、メンションで始まる一時セッション、DMで会話します。同じ会話の投稿をまとめて受け取り、返信・リアクション・ファイル添付で応えます。

## 星数曲线

```mermaid
xychart-beta
    title "shun-shobon/luna-chat 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-22", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 30 --> 34
    line [31, 33, 32, 33, 33]
```

2026-11-14 31 → 2026-12-12 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `16add41fe170` · [字段定义](../../DATASET.md)*
