# The-Flash-7/open-note

⭐ 63 · Dart · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/The-Flash-7/open-note) · [官网](https://opennote.zsdn.net) · 个人维护 · 中文 README

**给个人用户的本地优先智能笔记应用：笔记管理+可溯源问答+能动手的 Agent**

基于 Flutter 的跨平台（macOS/Windows/Linux）笔记应用，支持 Markdown/纯文本/代码三种格式、分类标签、全文搜索与 PDF 导出。核心机制包括：问答模式只读访问本地知识库、逐段标注来源；Agent 模式提供原生工具调用、需求契约、上下文压缩与多 Agent 委派，高风险操作默认需确认；知识库采用 FTS5 中文二元组、本地 ONNX 向量与 RRF 融合，引擎缺失时自动降级为全文检索；另支持音视频转录（内置 whisper.cpp）、实时语音转文字、任务自动化与 MCP 双向连接。数据以 SQLite 本地存储，API Key 经 AES-GCM 加密。无 AI 配置时部分功能回退为本地处理。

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

- 问答模式只读、先检索再回答、逐段标注 [S#] 来源
- Agent Harness：原生工具调用、需求契约、多 Agent 委派、高风险操作人工确认
- 本地知识库 FTS5 中文二元组 + ONNX 向量 + RRF 融合，引擎不可用时降级全文检索
- CLI 与 MCP Server（16 个工具）共享同一 SQLite schema v3

## 适用场景

- 在本地管理 Markdown 笔记并做语义检索与溯源问答
- 让 Agent 整理笔记、生成待办与日历提醒
- 把音视频/播客转成结构化笔记
- 通过 MCP 或 CLI 把笔记数据接入其他工具与脚本

## 场景标签

`知识库管理` `语义搜索` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L39: |**桌面优先**|macOS / Windows / Linux 原生编译|
> L149: - **没有 AI 也能用**：未配置服务商时，正文回退到本地分段，摘要使用本地提取，不会因为
> L242: RAG 的向量、文档解析与重排由 `engine/` 提供。没有引擎时，App 会自动降级为 FTS5 全文检索，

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23000ae98564` · [字段定义](../../DATASET.md)*
