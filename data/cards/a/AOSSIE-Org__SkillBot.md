# AOSSIE-Org/SkillBot

⭐ 32 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AOSSIE-Org/SkillBot) · 组织维护

**本地 Discord 问答机器人：用项目文档回答贡献者提问**

面向开源项目的 Discord 机器人：用户在频道中输入 /ask，SkillBot 从所选 GitHub 仓库的 README、CONTRIBUTING 等文档生成带来源链接的回答，文档无答案时声明无法回答。运行在用户自己的电脑上，通过安装包安装，无需服务器或 bot token；AI 可选本地 Ollama（Llama 3.2）或 OpenRouter 上的 Gemini/GPT/Claude。仅读取 /ask 消息，支持开机自启与离线提问暂存。Windows 版尚在商店上架流程中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于所选仓库的 README/CONTRIBUTING/SETUP/FAQ 等文档回答并附来源链接
- 本地运行：Llama 3.2 + Ollama，约 2 GB 下载，无需 API key
- 可选 OpenRouter 接入 Gemini、GPT、Claude 等
- 无需服务器或 bot token，安装后一键连接 Discord

## 适用场景

- 开源项目为新人贡献者自动解答安装与上手问题
- 减少维护者重复回答同类问题
- 在本地离线运行、保持提问数据不出本机

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L30: **SkillBot is a free, open-source Discord bot for open-source projects.** People type `/ask` and get the answer rig
> L31: there in Discord. It comes from the README and docs in your own GitHub repositories, with links to where it was fou
> L82: |**AI**|Llama 3.2, with the free app Ollama|Gemini, GPT, Claude and others|

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/SkillBot 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 32
    line [14, 16, 17, 18, 19, 20, 21, 22, 23, 25, 26, 31, 31]
```

2026-12-03 14 → 2027-01-02 31（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8b09aed606cb` · [字段定义](../../DATASET.md)*
