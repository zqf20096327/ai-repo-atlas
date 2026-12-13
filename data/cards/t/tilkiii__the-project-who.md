# tilkiii/the-project-who

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/tilkiii/the-project-who) · 个人维护

**从文本语料构建 AI 代理认知数字孪生的行为建模工具包**

开源 Python 框架，从公开语料、转录文本与文档中提取结构化心理语言学信号，构建带证据引用的认知数字孪生：词法标记贝叶斯估计、概念图谱与结构矛盾分析、Boltzmann-Gibbs 情景模拟、时间漂移追踪，所有结论回链到原文引文。提供 Python SDK、CLI、7 个 MCP 工具与多轮会话记忆；定量提取与图分析无需 API key，自然语言生成需配置任一 LLM 提供方或使用离线回退。明确声明非临床诊断用途，语料低于 20 词时输出数据不足状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 WhatsApp/Telegram/YouTube/社交媒体导出/PDF 等多源语料摄取与 PII 脱敏
- 7 个 MCP 工具（who_chat/who_simulate/who_explain 等）可接入 Claude Desktop/Cursor
- 证据引用机制：回复与模拟链接回原始语料引文与概念图谱关系
- 源撤销回滚（who revoke-source）清除派生向量、图谱节点与引文

## 适用场景

- 计算社会科学研究中对公开文本主体做行为模式建模
- 为 AI 代理配置基于真实语料的角色化对话与情景模拟
- 研究者在 Claude/Cursor 中通过 MCP 查询已建档目标的心理语言学画像
- 对自己的公开写作做自我孪生与写作风格演化追踪

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L19: **`who??`** is an open-source framework for **evidence-grounded cognitive digital twins and psycholinguistic behavi
> L22: - **Universal AI Stack & MCP Ready:** Works out of the box with **Anthropic Claude**, **OpenAI / ChatGPT**, **Googl
> L44: > *Exposes 7 read/research tools (`who_list_targets`, `who_get_profile`, `who_chat`, `who_simulate`, `who_explain`,

## 星数曲线

```mermaid
xychart-beta
    title "tilkiii/the-project-who 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-13 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `652b65525607` · [字段定义](../../DATASET.md)*
