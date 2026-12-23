# The-Flash-7/open-note

⭐ 63 · Dart · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/The-Flash-7/open-note) · [官网](https://opennote.zsdn.net) · 组织维护 · 中文 README

**本地优先的智能笔记 Agent 应用：检索引用、多Agent、音视频转笔记**

基于 Flutter 构建的跨平台桌面笔记应用，覆盖 Markdown/纯文本/代码三种格式与分类、标签、全文检索、PDF 导出。AI 部分包括：只读 Ask 模式（逐段引用来源、无依据时明示缺口）、可执行 Agent 模式（原生工具调用、需求契约、上下文压缩、多Agent委派、高风险操作人工确认）、FTS5 中文二元分词+本地向量+RRF 融合的本地知识库、SKILL.md 技能包与插件/MCP 双向支持、whisper.cpp 本地音视频转录与 macOS 菜单栏实时语音转文字。无 AI 提供商时回退到本地分段与摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ask 模式只读且逐段引用 [S#] 来源，无可靠依据时明示缺口
- Agent Harness：原生工具调用流式组装、需求契约、上下文压缩、多Agent委派
- 本地知识库：FTS5 中文二元分词+向量+RRF 融合，引擎不可用时回退全文检索
- whisper.cpp 本地转录音视频/链接，音频不出本机；支持 SKILL.md 技能与 MCP 双向

## 适用场景

- 把会议录音或播客链接转成结构化笔记并继续追问
- 在本地笔记上做带引用来源的复习问答与学习
- 通过技能包与插件自定义 Agent 工作流
- 让 Agent 从笔记中提取待办并接入日历提醒

## 场景标签

`知识库管理` `语义搜索` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L31: |**Notes workspace**|Markdown, plain text, and code formats; categories, tags, favorites, trash, full-text search, 
> L122: - **Works without AI**: If no provider is configured, the body falls back to local paragraph splitting and the sum
> L73: - **Native tool calls**: OpenAI-compatible providers, Anthropic, and Ollama each use their own `tools` protocol; to

## 星数曲线

```mermaid
xychart-beta
    title "The-Flash-7/open-note 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-24 62 → 2026-12-23 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `db9c94a4efaf` · [字段定义](../../DATASET.md)*
