# imDarshanGK/AI-dev-assistant

⭐ 87 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**开发者粘贴代码即获得 bug 检测、解释与改进建议的分析工具**

基于 FastAPI 的代码分析工作区：粘贴代码或上传 .zip 项目后返回解释（语言检测、复杂度、函数清单）、45+ 模式的 bug 检测（含行号与修复建议）、0-100 质量评分与 A-F 等级、改进建议与前后 diff 视图；支持 SSE 流式分析、WebSocket 多人协作、AI 聊天（配置 LLM 时使用，否则回退内置规则引擎）、分享链接与匿名历史。核心分析无需账号与 API key，可离线运行；LLM 通过环境变量接入，带重试与回退机制。提供 VS Code 扩展与 GitHub Action PR 机器人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 种语言专用 bug 模式检查，Python 另含 AST 深度分析
- LLM 可选：接入 OpenAI/Groq/Ollama 等 OpenAI 兼容 provider，未配置时回退规则引擎
- 核心分析无需账号与 API key，可完全离线运行
- ZIP 项目模式返回聚合评分与逐文件分解

## 适用场景

- 提交前检查代码中的常见 bug 模式与安全隐患
- 初学者获取代码的通俗解释与改进方向
- 通过 GitHub Action 在 PR 上自动评论分析结果
- 多人实时协作审阅同一段代码

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open-source AI-powered developer assistant that detects bugs, explains code in plain English, gives actionable i
> L39: |**Debug**|45+ pattern checks across 5 languages (plus AST-based deep analysis for Python), with exact line numbers
> L73: |**LLM-Ready**|Plug in OpenAI, Groq, Ollama, or any OpenAI-compatible provider via env vars - with retry/backoff an

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 79 --> 87
    line [83, 84, 83, 82, 81, 80, 83, 84, 86]
```

2026-11-19 83 → 2026-12-18 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2f7eaa1c64e1` · [字段定义](../../DATASET.md)*
