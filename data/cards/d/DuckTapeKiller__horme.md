# DuckTapeKiller/horme

⭐ 25 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/DuckTapeKiller/horme) · 个人维护

**Obsidian 本地优先 AI 助手插件：笔记问答、改写与语义检索**

运行在 Obsidian 中的社区插件，功能覆盖与笔记库对话（Vault Brain 检索+回答）、选中文本的校对/改写/扩展/摘要/翻译/事实核查、精确计数笔记、相关笔记侧栏、标签与摘要生成、概念笔记创建。默认通过 llama.cpp 等本地服务器运行聊天与嵌入模型，无需 API key；云端提供商为可选项且发送前需逐类内容授权。索引支持写后自动更新、混合语义与关键词检索、高亮条目、文件夹包含/排除及多嵌入服务器选择。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认接入 llama.cpp 本地服务器，无需 API key
- Vault Brain 混合检索（嵌入+关键词 RRF 融合）与写后自动增量索引
- 选中文本的七类改写操作，替换前显示原文与修改对照
- Skills/agent 模式：模型可调用 Wikipedia、DuckDuckGo 等工具并串联多步

## 适用场景

- 在不联网的前提下对自己的笔记库进行问答与语义检索
- 校对、改写、翻译选中的文字并逐处确认修改
- 为笔记自动建议标签、生成 frontmatter 摘要
- 借助工具联网查证并做带来源的事实核查

## 场景标签

`AI 助手` `聊天机器人` `知识库管理` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L3: **A private AI assistant for Obsidian that runs on your own computer.**
> L25: - **Stay private.** With a local model, nothing leaves your computer. Cloud providers are optional, and every kind 
> L88: 1. Open **Settings → Horme → Models**. **Provider** is already **llama.cpp (local)**, and the **Connection** line t

## 星数曲线

```mermaid
xychart-beta
    title "DuckTapeKiller/horme 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `caf935e0568f` · [字段定义](../../DATASET.md)*
