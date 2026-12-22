# maximskorohod/memobase

⭐ 23 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/maximskorohod/memobase) · 个人维护

**hermes-agent 的本地知识库插件：严格按来源引用作答**

面向 hermes-agent 的文档知识库插件：把 PDF/DOCX/HTML/MD/CSV、网页、YouTube 视频/频道、音频与 Obsidian 笔记摄入单个本地 SQLite 库，用 FTS5+向量混合检索（RRF 合并）回答问题。回答经四步约束：检索充分性门槛、无工具生成、逐句引文与原文精确比对、未通过则明确拒答。全离线模式可用 fastembed 本地嵌入，无 key 的 keyword 模式也可用；提供 install.ps1/install.sh 一键安装与 Telegram 配置向导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索 FTS5(BM25)+向量（Cloudflare BGE-M3 或本地 fastembed）经 RRF 合并
- 引文逐句与源文本精确/fuzzy 比对，未验证则诚实拒答
- 支持整频道 YouTube、带时间码的语音转写（Groq Whisper）、Obsidian vault 只读导入
- 内置 6 个不可关闭的防护：SSRF 检查、提示注入隔离、guest 集合配额与隔离区等

## 适用场景

- 让本地 agent 基于我的文档回答并给出可核验引文
- 把 YouTube 频道和语音记录建成可搜索的知识库
- 数据不出本地的 NotebookLM 替代工作流

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L2:  Плагин для hermes-agent, который превращает ваши файлы (PDF/DOCX/HTML/MD/TXT/CSV), веб-страницы, YouTube-видео и це
> L33: MemoBase закрывает обе дыры. Это как **NotebookLM, но локально и прямо внутри агента**: вы загружаете источники, а 
> L47: 1. **Гейт достаточности.** Прежде чем модель вообще получит право отвечать, MemoBase проверяет, нашёл ли поиск дост

## 星数曲线

```mermaid
xychart-beta
    title "maximskorohod/memobase 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-23 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e881c15fc113` · [字段定义](../../DATASET.md)*
