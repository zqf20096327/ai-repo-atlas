# AOSSIE-Org/SkillBot

⭐ 23 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AOSSIE-Org/SkillBot) · 组织维护

**本地运行的 Discord 机器人：从仓库文档回答贡献者问题**

面向开源社区的 Discord 问答机器人，以各仓库自身的 Markdown 文档为知识源回答贡献者的搭建与入门问题。启动及每日从列出的仓库复制文档到本地，按问题名称匹配合适文档（含大小预算截断）送入本地 Ollama 模型推理，无 API 费用、数据不出机器。问题按名称与关键词路由到对应仓库，必要时回退到 LLM 分类；每个问题开独立线程，无法回答的问题记入 gap_log.json 供维护者补文档。配置在 repo_metadata.py 与 .env 中完成，以 Python 进程方式常驻运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Ollama 的完全本地推理，无 API 费用且数据不出机器
- 按仓库关键词与文档文件名匹配的小型提示词策略
- 每问题独立 Discord 线程与歧义澄清追问机制
- gap_log.json 记录无法回答的问题以指引文档补齐

## 适用场景

- 让开源社区贡献者在 Discord 自助查询搭建与入门问题
- 为组织内多个仓库配置统一的文档问答机器人
- 通过 gap 日志发现社区文档缺失的部分

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6: **Skill Bot** is a Discord bot that answers contributors' questions about your project's repositories, using each re
> L12: * **What:** a bot that works out which repository a question is about, picks the docs from that repository that mat
> L25: * **Fully Local Inference**: Uses a local Ollama model (such as `llama3.2` or `qwen2.5:7b`). No contributor data le

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/SkillBot 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 24
    line [10, 11, 12, 14, 16, 17, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-26 10 → 2026-12-25 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `45b8e19a42a4` · [字段定义](../../DATASET.md)*
