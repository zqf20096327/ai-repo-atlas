# visresearch/WordAgent

⭐ 169 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/visresearch/WordAgent) · [官网](https://visresearch.github.io/WordAgent/) · 组织维护 · 中文 README

**通过 WPS/Word 加载项实现 AI 辅助写作的系统**

基于 agent 工作流（WenCe AI）的写作辅助系统：在 WPS 或 Microsoft Word 中安装加载项后，用户用自然语言获得写作建议、内容生成与结构优化。后端为 FastAPI + LangChain 的 ReAct Single Agent 循环，提供 read/search/generate/delete/edit_document 等文档工具，输出带样式信息的富文本并经 WPS 原生修订展示；支持 MCP Server 与 Skill 两种扩展机制。LLM API key 由用户自备，已测试多家 API；前端需 node 构建，后端可用 PyInstaller 打包或直接下载 Release 可执行文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载项嵌入 WPS/Word，agent 以 locate→read→understand→edit 工作流编辑文档结构
- 生成结果携带样式信息（标题/加粗/字体/缩进），按 Word 文档结构渲染
- 支持 MCP Server 与 Skill 两种可插拔工具扩展
- 上下文压缩、短期/长期记忆及 DOCX 公式的 LaTeX 读写

## 适用场景

- 在 Word/WPS 中用自然语言让 agent 修改、生成文章段落
- 通过 MCP Server 接入第三方 API（天气查询+图表生成）辅助写作
- 将可复用的写作流程封装为 Skill 供 agent 调用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: This project is an AI-assisted writing system based on an agent workflow: **WenCe AI**. After installing the **add-
> L79: In the backend Single Agent architecture, the system uses a standard ReAct agent loop. In each loop, the agent reas
> L163: This project has tested some LLM APIs and will continue testing and adapting more APIs. Current status:

## 星数曲线

```mermaid
xychart-beta
    title "visresearch/WordAgent 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 157 --> 170
    line [158, 160, 161, 162, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-21 158 → 2026-12-20 169（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1f28360c4bbe` · [字段定义](../../DATASET.md)*
