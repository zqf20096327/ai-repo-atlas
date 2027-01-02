# robertlmann02/nextcloud-talk-hermes-bridge

⭐ 21 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/robertlmann02/nextcloud-talk-hermes-bridge) · 个人维护

**为 Nextcloud Talk 接入 Hermes Agent 助手的桥接服务**

把 Hermes Agent 接入 Nextcloud Talk 的自托管集成：用户在 Talk 会话中发起自然语言请求，桥接调用管理员配置的 Hermes 模型与工具并回传回答。支持逐房间上下文与可选 SQLite 持久记忆、后台任务队列与进度通知、受保护操作的用户授权审批、语音转录（ffmpeg+whisper.cpp）、图像与 PDF 处理、定时投递，以及实验性的原生 Gateway 直连模式。需自备 Hermes 安装与模型配置，Docker 打包桥接本身而非模型运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Talk 内对话续写，支持最近上下文与可选持久记忆
- 受保护操作的认证式审批工作流（/approve、/deny）
- 语音消息转录（ffmpeg + whisper.cpp）、图像、PDF 处理
- 后台任务队列、房间级排序与 /jobs /cancel 任务检视

## 适用场景

- 在团队 Talk 房间里直接向 AI 提问并处理文档
- 把日常任务通过定时投递自动发到指定房间
- 在自托管基础设施上为家庭或小团队提供助手入口

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: **Intelligent AI assistance within Nextcloud Talk.**
> L68: - **Voice messages and audio files:** accessible recordings can be transcribed with configured ffmpeg and whisper.c
> L89: - A separately configured Hermes installation with the selected model/provider and supported transport. The default

## 星数曲线

```mermaid
xychart-beta
    title "robertlmann02/nextcloud-talk-hermes-bridge 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-13 19 → 2027-01-02 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6380588db630` · [字段定义](../../DATASET.md)*
