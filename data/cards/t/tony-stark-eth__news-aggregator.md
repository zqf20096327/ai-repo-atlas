# tony-stark-eth/news-aggregator

⭐ 18 · PHP · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tony-stark-eth/news-aggregator) · 个人维护

**自托管 AI 增强 RSS/Atom 聚合阅读器，含摘要分类**

基于 Symfony 8 + FrankenPHP + PostgreSQL 的自托管 RSS/Atom 聚合器，以 Docker 服务或 Tauri 2 桌面/Android 独立应用（PHP 编译为 WebAssembly + SQLite）两种形态运行。AI 功能包括分类、摘要、关键词提取、情感评分与多语言翻译，经 OpenRouter 免费模型调用并带规则回退；文章问答通过 pgvector 混合检索生成引用回答。无 AI key 时规则路径仍提供富化。提供 Google Reader/Fever API 同步、OPML 导入、故事聚类与去重。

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

- AI 分类/摘要/情感评分经 OpenRouter 免费模型，带规则回退与模型 failover 链
- 可配置 Ollama、LM Studio、vLLM 等 OpenAI 兼容端点替代 OpenRouter
- MCP 服务器供 Claude Code/Claude Desktop 检索与管理文章、告警、摘要
- Tauri 2 独立应用：PHP WebAssembly + SQLite 离线运行于 Android 与桌面

## 适用场景

- 在自己的服务器上聚合 RSS/Atom 并获得 AI 摘要与分类
- 与 Reeder、NetNewsWire 等阅读器双向同步已读与书签
- 用 Ask 问答检索自己订阅的文章并查看引用来源
- 无服务器场景下在手机/桌面离线阅读聚合内容

## 场景标签

`文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Self-hosted, AI-enhanced RSS/Atom news aggregator built with Symfony 8 + FrankenPHP. Run it on your server with Dock
> L51: - **AI-powered categorization & summarization** via OpenRouter free models (with rule-based fallback)
> L85: - **Own model endpoint** — run enrichment, chat, alerts and digests on Ollama, LM Studio, vLLM or any other OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "tony-stark-eth/news-aggregator 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ec2719d23dae` · [字段定义](../../DATASET.md)*
