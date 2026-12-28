# shun-shobon/luna-chat

⭐ 33 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shun-shobon/luna-chat) · 个人维护

**常驻 Discord 的自主个人 AI 代理：会话、记忆、心跳与定时任务**

以 Discord Bot 形式常驻的个人 AI 代理，通过 ChatGPT 订阅账号获取模型能力，执行依赖 pi。功能包括固定频道/DM/提及会话、无确认执行 shell 与文件操作、会话摘要写入日次与长期记忆、随机心跳推进 AGENDA 清单、cron 定时任务、关键词触发的意图计划、后台任务代理、本地 HTTP API 事件接入、Home Assistant 设备读取与控制、语音频道接入（经 speech.cpp 做语音识别与合成）以及 Linux 专属的桌面操作。README 以专门章节警告其以宿主机权限运行、无输入隔离，要求置于可信环境。提供 Docker 镜像与 native（mise/Node.js/pnpm）两种运行方式。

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

- 会话摘要与 MEMORY.md 长期记忆的每日整理机制
- cron 定时任务支持 check 前置 shell 条件触发
- Home Assistant 实体监控与 Assist 会话代理接入
- 语音频道：speech.cpp 识别/合成，支持文字或语音回复

## 适用场景

- 在 Discord 里有一个可对话、可定时做事的私人代理
- 让代理盯着家里的 Home Assistant 设备变化并自动行动
- 通过语音频道与代理对话或让它加入讨论

## 场景标签

`聊天机器人` `AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Lunaは、Discordに常駐して会話し、自分でスケジュールを回して動く個人用のAIエージェントです。ChatGPTのサブスクリプションでモデルを使い、エージェントの実行には pi を使います。1つの配置につき、1つのDiscor
> L22: - **ツールの実行**：シェル、ファイル操作、Web検索、画像生成などを、ホスト上で確認なしに実行します。

## 星数曲线

```mermaid
xychart-beta
    title "shun-shobon/luna-chat 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-10", "2026-12-28"]
    y-axis "stars" 31 --> 34
    line [33, 32, 33, 33]
```

2026-11-29 33 → 2026-12-28 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `00b53f00e1a4` · [字段定义](../../DATASET.md)*
