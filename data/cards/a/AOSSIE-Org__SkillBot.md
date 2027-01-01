# AOSSIE-Org/SkillBot

⭐ 31 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AOSSIE-Org/SkillBot) · 组织维护

**开源社区维护者的 Discord 问答助手，从项目文档作答**

面向 GitHub 开源组织维护者的 Discord 机器人：新成员在频道中用 /ask 提问，SkillBot 读取所选项目的公开文档（README、CONTRIBUTING、SETUP、FAQ 等）生成带来源链接的回答，文档无答案时明确告知而非猜测。Windows 10/11 桌面应用形式分发（Microsoft Store 上架中），AI 可本地运行（Llama 3.2 经 Ollama）或经 OpenRouter 调用云模型；自托管版本在 self-hosted 分支。GPL-3.0 许可，接收 AOSSIE 组织维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /ask 命令回答问题并附文档来源链接，可核查
- 本地 AI（Llama 3.2 + Ollama，约 2GB 下载）或 OpenRouter 云模型双通道
- 隨系统自启动，离线期间的问题保存后补答
- 仅读取 /ask 消息，问答经服务中转后即删除

## 适用场景

- 开源项目重复回答新人的安装/入门问题
- 让新贡献者在 Discord 中直接获得带出处的指引
- 维护者发现文档缺失的常见问题点

## 场景标签

`RAG` `文档问答` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: With SkillBot they type `/ask` and get the answer right there in Discord. It comes from your GitHub organization's 
> L40:  The AI you want Free on your own computer, or Gemini, GPT, Claude and others through OpenRouter.
> L67: |**AI**|Llama 3.2, with the free app Ollama|Gemini, GPT, Claude and others|

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/SkillBot 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 32
    line [12, 14, 16, 17, 18, 19, 20, 21, 22, 23, 25, 26, 31, 31]
```

2026-12-02 12 → 2027-01-01 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `85bed1ac6234` · [字段定义](../../DATASET.md)*
