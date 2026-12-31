# imDarshanGK/AI-dev-assistant

⭐ 98 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**给开发者的代码分析工作台：检测 bug、解释代码并给出改进建议**

FastAPI 后端加静态 HTML 前端的代码分析工作台：粘贴代码或上传 .zip（最多 20 个文件）即可获得语言检测、逐行 bug 检测（45+ 模式覆盖 7 种语言，Python 另有 AST 深度分析）、0-100 质量评分与前后对比 diff，另提供 AI 对话、SSE 流式分析、WebSocket 多人协作、JWT 账号体系与匿名历史记录。核心分析无需账号与 API key，完全离线可用；LLM 为可选项，未配置时 /chat 回退到规则引擎。提供 VS Code 扩展与 GitHub Action PR 机器人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45+ bug 模式检测覆盖 Python/JS/TS/Java/C++，Python 含 AST 分析
- 可选接入 OpenAI/Groq/Ollama 等 OpenAI 兼容提供商，未配置时回退规则引擎
- WebSocket 多人实时协作与 SSE 流式分析
- VS Code 扩展（v0.1.0）与 GitHub Action PR 分析机器人

## 适用场景

- 提交代码前检查 bug 并获得带行号的修复建议
- 对上传的整个项目 zip 生成聚合质量评分与逐文件报告
- 团队通过共享会话实时协作编辑并评论代码
- 在 PR 上自动评论变更代码的分析结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L42: |**Ask AI**|Chat about your specific code - answered by an LLM when configured, or a rule-based fallback when not|
> L73: |**LLM-Ready**|Plug in OpenAI, Groq, Ollama, or any OpenAI-compatible provider via env vars - with retry/backoff an
> L140: The app can still run without external AI providers when `LLM_ENABLED=false`. Accounts, history, favorites, and li

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 79 --> 99
    line [82, 81, 80, 83, 84, 86, 87, 89, 90, 93, 94, 96, 98]
```

2026-12-02 82 → 2026-12-31 98（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7fa4ac9f53ba` · [字段定义](../../DATASET.md)*
