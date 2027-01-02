# visresearch/WordAgent

⭐ 169 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/visresearch/WordAgent) · [官网](https://visresearch.github.io/WordAgent/) · 组织维护 · 中文 README

**通过 WPS/Word 加载项提供 AI 智能体写作辅助的系统**

基于 Agent 工作流的 AI 辅助写作系统（WenCe AI）：用户在 WPS 或 Microsoft Word 中安装加载项后，以自然语言驱动后端 ReAct Agent 循环，通过 search_document/read_document/delete_document/generate_document 等工具完成定位、阅读、编辑与内容生成，并保留标题、字体、缩进等样式信息。支持 MCP Server 与 Skill 两种可插拔扩展、上下文压缩与短期/长期记忆。后端为 Python/FastAPI/LangChain，前端 Node.js 构建；LLM API key 由用户提供，支持多主流厂商接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 WPS/Word 内通过自然语言驱动 ReAct Agent 完成文档读写与编辑
- 生成结果包含标题/正文样式、加粗、缩进等富文本样式信息
- 支持 MCP Server 与 Skill 两种可插拔工具扩展机制
- 兼容多家 LLM API，key 由用户自行提供

## 适用场景

- 在 WPS/Word 里用自然语言让 AI 改写、扩写或调整文章结构
- 调用外部 API（如天气、图表服务）后生成含图表的文章
- 对 Word 文档中表格内容做保留格式的小幅修改

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L15: This project is an AI-assisted writing system based on an agent workflow: **WenCe AI**. After installing the **add-
> L21: 1. **Multi-version and cross-platform support**: built on widely used office software with a Codex-style Word add-i
> L76: In the backend Single Agent architecture, the system uses a standard ReAct agent loop. In each loop, the agent reas

## 星数曲线

```mermaid
xychart-beta
    title "visresearch/WordAgent 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2027-01-02"]
    y-axis "stars" 160 --> 170
    line [161, 162, 164, 165, 166, 167, 168, 169, 169]
```

2026-12-04 161 → 2027-01-02 169（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fd0f3de732ac` · [字段定义](../../DATASET.md)*
