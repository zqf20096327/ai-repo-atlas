# imDarshanGK/AI-dev-assistant

⭐ 87 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**给开发者的代码分析工具：检错、解释代码并给出改进建议**

QyverixAI 是一个代码分析工作区：粘贴代码或上传 .zip 项目，获得语言检测、英文摘要、45+ 模式的 bug 检查（Python/JS/TS/Java/C++，Python 另含 AST 深度分析）、0-100 质量评分与前后 diff、AI 聊天，以及基于 WebSocket 的多人实时协作。FastAPI 后端 + 静态前端，支持 SSE 流式输出、匿名历史、分享链接、GitHub Action PR 机器人。无账户与 API key 即可离线运行核心分析；配置 LLM key 后 /chat 从规则回退升级为 LLM 回答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45+ bug 模式检查覆盖 5 种语言，Python 另有 AST 级未用导入/死代码分析
- 可接入 OpenAI、Groq、Ollama 或任意 OpenAI 兼容 provider，未配置时回退规则引擎
- SSE 流式分析与 WebSocket 多人实时协作、共享评论
- GitHub Action 工作流在 PR 上自动评论分析结果

## 适用场景

- 提交代码前检查 bug 并获得修复建议
- 理解他人代码的英文摘要与函数清单
- 团队协作会话中共同编辑并讨论代码
- 在 CI 中对 PR 变更文件做自动分析评论

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open-source AI-powered developer assistant that detects bugs, explains code in plain English, gives actionable i
> L34: QyverixAI is a code analysis workspace. Paste any code - or drop a whole project as a `.zip` - and get this back in
> L42: |**Ask AI**|Chat about your specific code - answered by an LLM when configured, or a rule-based fallback when not|
> L73: |**LLM-Ready**|Plug in OpenAI, Groq, Ollama, or any OpenAI-compatible provider via env vars - with retry/backoff an

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 79 --> 88
    line [84, 83, 82, 81, 80, 83, 84, 86, 87, 87]
```

2026-11-21 84 → 2026-12-20 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4a6cf3dbd1f4` · [字段定义](../../DATASET.md)*
