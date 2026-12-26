# tokoriai/tokori

⭐ 10 · TypeScript · AGPL-3.0 · 推送 2026-07-19 · [GitHub](https://github.com/tokoriai/tokori) · [官网](https://tokori.ai) · 组织维护

**本地优先的 AI 语言学习桌面工具：对话、查词与间隔重复复习**

Tokori 是面向语言学习者的桌面工作区，围绕大量输入（读/听）—查词—间隔重复的循环构建。AI 导师用目标语言输出内容，点击任意词即可查看发音、释义并一键存入词库；词库数据基于 CC-CEDICT、JMdict 等开放词典。复习采用 FSRS 算法，提供五种学习模式，含手写笔顺练习。阅读器可导入书籍、文章或 YouTube 字幕并由 AI 改写难度，附带 TTS 音频。数据以 SQLite 文件本地存储，离线可用、无账号与遥测；模型由用户自备 API key。源码为 AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点击取词：聊天、阅读器、笔记共享同一词弹窗，支持发音、释义与一键存词
- FSRS 间隔重复与五种学习模式（含实时笔顺纠正的手写练习）
- 多 Provider 接入：Ollama、OpenAI、Anthropic、Gemini、OpenRouter、MiniMax
- 本地 HTTP API 与内置 MCP server，供 agent 与外部工具读写工作区

## 适用场景

- 与 AI 导师用目标语言对话并随手积累生词卡片
- 导入书籍或文章做分级阅读与逐词查词
- 追踪观看视频/播客的沉浸时长并估算 HSK/JLPT/TOPIK 水平

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A local-first AI tutor for language learners — chat in your target language, click any word to define and save it, 
> L21: - **Bring your own model.** Ollama, OpenAI, Anthropic, Gemini, OpenRouter, or MiniMax — API keys stay on your machi
> L24: - **A reader that meets your level.** Import a book, article, or YouTube transcript; the AI can rewrite any passage

## 星数曲线

```mermaid
xychart-beta
    title "tokoriai/tokori 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `579853f69ca9` · [字段定义](../../DATASET.md)*
