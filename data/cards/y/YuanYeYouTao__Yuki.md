# YuanYeYouTao/Yuki

⭐ 33 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/YuanYeYouTao/Yuki) · 个人维护 · 中文 README

**自托管的社交型 AI Agent，跨 QQ/Telegram/飞书运行**

Yuki 是一个以 Python 3.12 编写的开源、自行部署的多平台 Agent 服务：可部署在 Docker 容器中，通过 Yuki Desktop 或安装脚本（install.sh）安装。它把 Codex、Claude Code、Antigravity 等编码 Agent 作为子任务调度（支持 ACP v1 协议），提供断点续跑、持久化 Linux 工作区、长期记忆、群成员识别与记忆管理等能力。限制：主模型需支持工具调用，群友之间可通过它互相查询记忆，完整访问用户电脑需手动开启。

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

- 调度 Codex/Claude Code/Antigravity 等编码 Agent，支持 ACP v1 协议接入
- 任务断点续跑与持久化容器工作区（终端/Python/Node.js/Git/浏览器）
- 长期记忆管理：/ai memory 查看、纠正、撤回，/ai forgetme 忘却
- 支持 Chat Completions、Responses、Claude Messages、Gemini 四种模型协议

## 适用场景

- 在服务器上部署一个长期在线、接入 QQ/Telegram/飞书的个人 Agent
- 把编码任务派给 Codex 或 Claude Code 并由 Yuki 监督进度
- 在群聊中让 Agent 识别并记住每位成员
- 通过 Yuki Desktop 在本机部署并管理自己的多台设备

## 场景标签

`Agent 记忆` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L16: Yuki 是一个开源、自己部署的 superagent，工作能力非常强。御三家的 Codex、Claude Code 和 Antigravity，她都能像调用自己的 subagent 一样调用，缓存命中率还一直很高。她也支持 AC
> L70: - **群里每个人她都认识。** 换昵称、改群名片，她照样认得。你把 QQ、Telegram 和桌面端绑到一起，她就知道都是你。
> L95: |在自己电脑上用，最简单|装好 Docker，打开 Yuki Desktop，选「在本机部署 Yuki」，跟着填完就能聊天|

## 星数曲线

```mermaid
xychart-beta
    title "YuanYeYouTao/Yuki 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 33]
```

2026-12-02 28 → 2027-01-01 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f6e1bcf0a3cf` · [字段定义](../../DATASET.md)*
