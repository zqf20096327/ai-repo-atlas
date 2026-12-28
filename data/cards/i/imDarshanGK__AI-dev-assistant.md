# imDarshanGK/AI-dev-assistant

⭐ 94 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**面向开发者的 AI 代码分析工具：检测 bug、解释代码、给出改进建议**

基于 FastAPI 的代码分析工作区：粘贴代码或上传 zip 项目，返回解释、45+ 模式的 bug 检测（覆盖 Python/JS/TS/Java/C++ 等）、质量评分与修改 diff；支持 SSE 流式分析、WebSocket 多人协作、AI 聊天、匿名历史与分享链接。核心分析无需账号与 API key，可完全离线以规则引擎运行；配置 LLM_API_KEY 后 /chat 等功能切换为 LLM 后端。提供 GitHub Action PR 机器人与 VS Code 扩展。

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

- 45+ bug 模式检测，5 种语言专用检查，Python 另有 AST 深度分析
- 可选接入 OpenAI/Groq/Ollama 等 OpenAI 兼容后端，无 key 时回退规则引擎
- zip 项目分析、SSE 流式输出、WebSocket 多人协作编辑
- GitHub Action PR 机器人与 VS Code 扩展接入同一 API

## 适用场景

- 提交代码前检查 bug 与质量问题并获取修复建议
- 让初学者阅读不熟悉的代码并获得通俗解释
- 在 PR 中自动分析变更文件并评论结果
- 团队多人实时协作审查同一段代码

## 场景标签

`代码审查` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L34: QyverixAI is a code analysis workspace. Paste any code - or drop a whole project as a `.zip` - and get this back in
> L42: |**Ask AI**|Chat about your specific code - answered by an LLM when configured, or a rule-based fallback when not|
> L140: The app can still run without external AI providers when `LLM_ENABLED=false`. Accounts, history, favorites, and li

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 79 --> 95
    line [83, 82, 81, 80, 83, 84, 86, 87, 89, 90, 93, 94]
```

2026-11-29 83 → 2026-12-28 94（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2924f198b47f` · [字段定义](../../DATASET.md)*
