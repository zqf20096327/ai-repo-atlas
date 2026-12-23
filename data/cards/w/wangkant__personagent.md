# wangkant/personagent

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wangkant/personagent) · 个人维护 · 中文 README

**多平台拟人聊天 agent：自主人格、记忆与发言判断**

personagent 是运行在用户自己电脑上的拟人化聊天 agent：可接入 QQ、微信、Telegram、Discord 等 22 个聊天平台及本地窗口与编码助手；提供 7 个预设人格、Tavern 角色卡导入、按聊天的记忆（摘要/事件/事实）、从群聊纠正中学习并记录可回滚的变更；由模型判断是否发言， nighttime 安静；支持任何 OpenAI 兼容模型与网页搜索、MCP 工具；一行脚本安装，自带 Python，支持 Docker 与服务器部署。敏感信息（密码/卡号/身份证号）不保存为笔记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个聊天平台一个页面接入，扫码或粘贴配置
- 每个聊天的独立记忆（摘要、事件、人物事实），Activity 视图可遗忘/恢复
- 从群聊纠正中学习，变更全部留档可回滚
- 支持 OpenAI 兼容模型与 MCP 工具、网页搜索

## 适用场景

- 让有人格的 bot 在群聊/私聊中代我聊天
- 在 Claude Code/Codex 编码时与同一角色对话
- 用本地 Ollama 模型零 key 试用

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An agent that behaves like a person, on every platform you use. It has a character of its own, remembers, learns fr
> L12: personagent runs on your own computer and keeps everything it stores there. It works wherever you do: in group chat

## 星数曲线

```mermaid
xychart-beta
    title "wangkant/personagent 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-24 23 → 2026-12-23 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2ad6afd27507` · [字段定义](../../DATASET.md)*
