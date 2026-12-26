# Kallamo/Kallamo

⭐ 62 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Kallamo/Kallamo) · [官网](https://kallamo.com) · 组织维护

**本地优先的角色扮演与长篇写作桌面工作室**

Kallamo 是一个本地优先的 Electron 桌面应用，面向角色扮演与长篇写作用户：每次回复后记录场景、时间、人物关系与角色所知内容（Narrative State），按单一视角构建下一轮回复；写作台只修改选定段落并以建议形式呈现，Worldbuild 管理角色、地点、阵营与世界规则并可整体导出为 .klwb 文件。用户自带模型与密钥（BYOK），章节、聊天、世界与记录全部存于本机 SQLite 数据库，嵌入、检索与打标在本机离线运行。提供 Windows/macOS/Linux 安装包与源码构建。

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

- Narrative State 在每轮回复后记录场景、时钟、物品与关系，事实与角色信念分开保存
- BYOK：接入 OpenAI、Anthropic、Google AI、Bedrock、OpenRouter、Ollama、LM Studio 等后端
- 嵌入、搜索与打标在本机离线运行（multilingual-e5-small），一次性下载后免费
- Worldbuild 世界（角色/地点/阵营/日历）以 .klwb 文件整体迁移

## 适用场景

- 用自有 API key 或本地模型进行角色扮演式互动叙事
- 长篇小说章节写作时保持世界设定与角色记忆一致
- 构建带日历与规则的虚构世界并整体分享给他人
- 数据不出本机的本地优先创作环境

## 场景标签

`聊天机器人` `AI 写作` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L16: Kallamo is a local-first studio for roleplay and long-form writing. After every reply it writes down what happened,
> L71: Connect OpenAI, Anthropic, Google AI, Vertex AI, AWS Bedrock, OpenRouter, Ollama, LM Studio or any compatible serve

## 星数曲线

```mermaid
xychart-beta
    title "Kallamo/Kallamo 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 39 --> 64
    line [41, 43, 46, 47, 48, 49, 53, 54, 55, 57, 58, 59, 62, 62]
```

2026-11-27 41 → 2026-12-26 62（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f07d2c7d3f32` · [字段定义](../../DATASET.md)*
