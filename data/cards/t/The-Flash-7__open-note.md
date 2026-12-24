# The-Flash-7/open-note

⭐ 63 · Dart · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/The-Flash-7/open-note) · [官网](https://opennote.zsdn.net) · 组织维护 · 中文 README

**本地优先的智能笔记 Agent 应用：检索问答、工具执行与音视频转笔记**

基于 Flutter 与 Python 的跨平台笔记应用（macOS/Windows/Linux），数据存储于本地 SQLite。核心机制：Ask 模式只读访问本地笔记，先检索后回答并逐段标注引用，无依据时明确说明空白；Agent 模式提供原生工具调用、需求契约、上下文压缩与多 Agent 委派，高风险操作需人工确认。知识库采用 FTS5 中文二元分词加本地向量加 RRF 融合，引擎不可用时回退全文检索。音视频转写使用本地 whisper.cpp，音频不出本机；未配置模型提供商时转写结果回退为本地分段处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ask 模式逐段引用本地笔记来源，无依据时明确说明而非补足
- Agent Harness：原生工具调用、需求契约、上下文压缩、多 Agent 委派
- 本地知识库：FTS5 中文二元分词 + 本地向量 + RRF 融合
- whisper.cpp 本地转写音视频，兼容 Agent Skills 的 SKILL.md 技能包与 MCP 双向接入

## 适用场景

- 把会议录音或播客链接转成结构化笔记
- 基于自己的笔记做逐段可溯源的学习问答
- 让 Agent 代为整理笔记、建任务并设提醒
- 通过 SKILL.md 与插件扩展自定义工作流

## 场景标签

`知识库管理` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L25: #### OpenNote 3.3 has a brand-new Agent Harness core that lets Cici retrieve, cite, organize, and execute in a real
> L32: |**❓ Ask mode**|Read-only access to local notes; retrieval before answering, cited sources in every paragraph, and 
> L61: - **Retrieve first, then answer**: Relevant source passages are retrieved before answering. Factual paragraphs cite

## 星数曲线

```mermaid
xychart-beta
    title "The-Flash-7/open-note 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-24"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-25 62 → 2026-12-24 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `71ff5891c7df` · [字段定义](../../DATASET.md)*
