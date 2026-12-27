# AOSSIE-Org/SkillBot

⭐ 25 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/AOSSIE-Org/SkillBot) · 组织维护

**面向 Discord 开发者社区的本地文档问答机器人，为维护者减负**

Discord 机器人：新贡献者用 /ask 提问，机器人基于 GitHub 组织自身项目文档生成带出处的回答，并附源文件链接，减少维护者重复回答。支持本地运行（Llama 3.2 + Ollama，约 2 GB 下载）或经 OpenRouter 使用 Gemini/GPT/Claude；无需 API key 配置，随系统自启，离线期间的问题保存后补答。Windows 10/11 安装包标注 coming soon；自托管版本位于 self-hosted 分支。GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /ask 问答，每条回答附文档源文件链接
- 本地模式：Llama 3.2 经 Ollama 运行，无需 API key
- OpenRouter 接入 Gemini/GPT/Claude 等云端模型
- 仅读取 /ask 内容，离线提问保存后自动补答

## 适用场景

- 开源组织让新人自助查询项目文档
- 减少维护者重复回答搭建与入门问题
- 需要回答可溯源的社区支持渠道

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: With Skill Bot they type `/ask` and get the answer right there in Discord. It comes from your GitHub
> L34: |AI|Llama 3.2, with the free app Ollama|Gemini, GPT, Claude and others|

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/SkillBot 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 10 --> 26
    line [11, 12, 14, 16, 17, 18, 19, 20, 21, 22, 23, 25]
```

2026-11-28 11 → 2026-12-27 25（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `be33373b8ea4` · [字段定义](../../DATASET.md)*
