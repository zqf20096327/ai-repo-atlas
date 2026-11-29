# The-Flash-7/open-note

⭐ 62 · Dart · NOASSERTION · 推送 2026-11-07 · [GitHub](https://github.com/The-Flash-7/open-note) · [官网](https://opennote.zsdn.net) · 个人维护 · 中文 README

**跨平台智能笔记应用，内置本地知识库问答与 Agent 助手**

OpenNote 是一款 Flutter 构建的跨平台笔记应用，覆盖 Markdown/富文本/纯文本/代码四种编辑格式、树形分类、标签、网页剪报、导入导出，以及视频转笔记（本地 whisper.cpp 转录 + AI 整理）。AI 部分包括：Cici Agent 助手（ReAct 推理、21 个笔记操作技能）、本地向量语义搜索（ChromaDB + ONNX 运行 embeddinggemma-300m）、以及从对话提取用户偏好的记忆系统。桌面安装包从 Releases 下载，支持 MCP 协议并提供 CLI 与 MCP 包（PyPI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cici Agent：ReAct 推理引擎 + 21 个自动化笔记操作技能
- 本地向量语义搜索：ChromaDB + ONNX 本地运行 embeddinggemma-300m，RRF 混合检索
- 视频转笔记：whisper.cpp 本地离线转录，三档模型按内存推荐
- 记忆系统：自动提取用户画像/事实/经验，含置信度衰减策略

## 适用场景

- 用自然语言让 Agent 检索、编辑、合并、总结笔记
- 把教程视频或会议录音转录成结构化笔记
- 在本地建立笔记知识库做语义问答
- 通过 MCP 协议或 CLI 在终端操作笔记

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L44: > 一款拥有长期记忆和自我进化能力的跨平台智能笔记 Agent，内置聪明又贴心的智能 AI 助手 Cici。得益于巧妙的`记忆提取-经验总结-自我反省-知识整理-召回反哺`的闭环进化架构设计，你的 Cici 会越来越懂你，越用越默
> L52: - **4 种编辑格式**：Markdown、富文本 (Quill)、纯文本、代码编辑器（语法高亮）
> L129: - **多 AI 提供商**：DeepSeek、OpenAI、Claude (Anthropic)、百炼、智谱、百度、混元、Kimi、火山、Ollama (本地)、自定义兼容 API

## 星数曲线

```mermaid
xychart-beta
    title "The-Flash-7/open-note 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 58 --> 63
    line [59, 60, 61, 62, 62]
```

2026-10-27 59 → 2026-11-29 62（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `83568d3859e1` · [字段定义](../../DATASET.md)*
