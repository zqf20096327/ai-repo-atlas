# Kallamo/Kallamo

⭐ 48 · JavaScript · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/Kallamo/Kallamo) · [官网](https://kallamo.com) · 组织维护

**本地优先的角色扮演与长篇写作桌面应用**

Kallamo 是一个本地优先的 Electron 桌面应用，面向角色扮演和长篇写作用户。核心机制是 Narrative State：每轮回复后自动记录场景、时间、人物关系与各角色的知识/信念，下轮回复基于该记录生成。包含角色扮演聊天、Writing Desk 章节编辑、Worldbuild 世界设定（.klwb 文件）与记忆/知识库四部分；嵌入、搜索和打标在本地离线运行，数据存于本机 SQLite，用户自带模型 key。提供三平台安装包，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Narrative State 在每轮回复后记录场景、时间、库存与各角色知识信念
- 本地嵌入与混合搜索（multilingual-e5-small），数据存于本机 SQLite
- Writing Desk 只对选定段落给出建议，由作者接受或拒绝
- 支持接入多家云模型服务或本地模型服务器

## 适用场景

- 带有持续世界观与角色记忆的 AI 角色扮演
- 在章节写作中按段落获取 AI 修改建议
- 把人物、地点、派系等设定整理为可导出的世界文件

## 场景标签

`聊天机器人` `AI 写作` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L16: Kallamo is a local-first studio for roleplay and long-form writing. After every reply it writes down what happened,
> L71: Connect OpenAI, Anthropic, Google AI, Vertex AI, AWS Bedrock, OpenRouter, Ollama, LM Studio or any compatible serve
> L186: |**Runtime**|Electron 31|Desktop shell, native OS integration|

## 星数曲线

```mermaid
xychart-beta
    title "Kallamo/Kallamo 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 19 --> 50
    line [34, 21, 39, 40, 41, 43, 46, 47, 48, 48]
```

2026-11-01 34 → 2026-12-04 48（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5b3a18b0e144` · [字段定义](../../DATASET.md)*
