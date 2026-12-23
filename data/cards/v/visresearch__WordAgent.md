# visresearch/WordAgent

⭐ 169 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/visresearch/WordAgent) · [官网](https://visresearch.github.io/WordAgent/) · 组织维护 · 中文 README

**面向 WPS/Word 用户的 AI 智能体写作辅助加载项系统**

基于 agent 工作流的 AI 辅助写作系统 WenCe AI：在 WPS 或 Microsoft Word 中安装加载项后，用户用自然语言交互获得写作建议、内容生成与结构优化。后端采用 FastAPI + LangChain 的 ReAct 单智能体循环，通过 search/read/generate/delete/edit 等文档工具操作原生文档结构，生成结果带样式信息并以修订形式呈现；支持 MCP Server 与 Skill 两种可插拔扩展，支持 LangSmith 追踪。LLM API key 由用户提供，安装需 Node v22 与 Python 3.11。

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

- 智能体按 locate→read→understand→edit 工作流调用文档工具完成编辑
- 生成内容含标题/字体/缩进等样式信息，经 Word 原生修订可审阅
- 支持 MCP Server 与 Skill 两种自定义工具扩展
- 适配 Windows/Linux/macOS 并提供各平台打包发布文件

## 适用场景

- 在 WPS/Word 里用自然语言让 AI 修改和润色文档段落
- 让智能体读取文档结构后生成符合样式的正文内容
- 通过配置 MCP Server 让写作智能体调用天气、图表等第三方 API

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: This project is an AI-assisted writing system based on an agent workflow: **WenCe AI**. After installing the **add-
> L76: In the backend Single Agent architecture, the system uses a standard ReAct agent loop. In each loop, the agent reas

## 星数曲线

```mermaid
xychart-beta
    title "visresearch/WordAgent 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 157 --> 170
    line [158, 160, 161, 162, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-24 158 → 2026-12-23 169（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `319d6226e1e0` · [字段定义](../../DATASET.md)*
