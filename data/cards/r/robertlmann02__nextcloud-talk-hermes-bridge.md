# robertlmann02/nextcloud-talk-hermes-bridge

⭐ 19 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/robertlmann02/nextcloud-talk-hermes-bridge) · 个人维护

**把 Hermes Agent 接入 Nextcloud Talk 的自托管桥接**

面向已有 Nextcloud Talk 的自托管运维者：通过签名 webhook 把 Talk 机器人接入独立部署的 Hermes CLI，用户在聊天中提问、上传文件并接收回答。机制上提供持久队列与每房间有序任务、短期上下文与可选 SQLite 记忆、受保护的工具审批（/approve、/deny）、定时报告投递（cron 插件需另行安装），本地用 ffmpeg+whisper.cpp 转录音频、pdftotext 提取 PDF。要求 Linux、HTTPS 反代与单独安装的 Hermes CLI；自托管不改变外部模型处理的位置。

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

- 签名 webhook 收发与用户/房间准入及工具授权交集控制
- 持久队列、任务检查/取消与执行者绑定的受保护操作审批
- 可选 SQLite 本地记忆与房间级上下文隔离
- 本地音频转录（ffmpeg+whisper.cpp）与有界 PDF 文本提取

## 适用场景

- 在 Nextcloud Talk 里向 Hermes Agent 提问并延续对话
- 控制允许哪些用户、房间、工具接入聊天机器人
- 通过聊天接收定时报告与告警

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Connect a Talk bot to an operator-configured Hermes Agent installation. Ask questions, work with supported attachmen
> L20: - Conditional image access for Hermes vision, local audio transcription, and bounded PDF text extraction.
> L41: - A separately installed and configured Hermes CLI supporting `chat --query-file`, `--oneshot`, `--quiet`, `--sourc

## 星数曲线

```mermaid
xychart-beta
    title "robertlmann02/nextcloud-talk-hermes-bridge 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-13 19 → 2026-12-14 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1cf204efe9b2` · [字段定义](../../DATASET.md)*
