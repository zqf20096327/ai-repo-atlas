# YuanYeYouTao/Yuki

⭐ 33 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/YuanYeYouTao/Yuki) · 个人维护 · 中文 README

**自部署的跨聊天平台个人 AI agent，有记忆有身份**

开源、自托管的社会化 AI agent，接入 QQ、Telegram、飞书/Lark 与自有桌面客户端。核心机制包括：把 Codex、Claude Code、Antigravity 等编码 agent 以 subagent 方式调用（原生 app-server 协议、Agent SDK、ACP v1），容器内自带终端/Python/Node.js/Git/浏览器的 Linux 工作区，任务断点续跑，群成员级长期记忆与可撤回的记忆管理（/ai memory、/ai forgetme）。要求主模型支持工具调用，安装提供 Docker 与服务器安装脚本两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP v1 / app-server 协议调用 Codex、Claude Code、Antigravity 等编码 agent 并跟踪进度
- 容器内 Linux 工作区持久保存文件与已装软件，支持快照与恢复
- 群成员级长期记忆，支持查看、纠正、撤回与遗忘
- 支持 Chat Completions、Responses、Claude Messages、Gemini 四种协议

## 适用场景

- 在 QQ/Telegram/飞书群里部署一个认识每个成员、有长期记忆的 AI 同事
- 把编码任务派给 Codex/Claude Code 并由她跟进与叫停
- 服务器 24 小时在线的个人 agent，意外重启后接着断点干活

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Yuki 是一个开源、自己部署的 superagent，工作能力非常强。御三家的 Codex、Claude Code 和 Antigravity，她都能像调用自己的 subagent 一样调用，缓存命中率还一直很高。她也支持 AC
> L22: 她也不只是住在聊天软件里。她住在容器里，有一台自己长期用的电脑。意外重启了，任务也不会消失，她会接着上一次的断点继续干活。你的几台设备，她也能一起管。
> L85: - **群里每个人她都认识。** 换昵称、改群名片，她照样认得。你把 QQ、Telegram 和桌面端绑到一起，她就知道都是你。

## 星数曲线

```mermaid
xychart-beta
    title "YuanYeYouTao/Yuki 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 33, 33]
```

2026-12-03 29 → 2027-01-02 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f12a693e7518` · [字段定义](../../DATASET.md)*
