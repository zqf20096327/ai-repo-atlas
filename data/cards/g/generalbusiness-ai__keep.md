# generalbusiness-ai/keep

⭐ 41 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/generalbusiness-ai/keep) · [官网](https://docs.keepnotes.ai/guides/quickstart/) · 组织维护

**为 AI agent 提供反思式语义记忆存储与检索的工具**

keep 是一个面向 AI agent 的记忆系统：将笔记、文件、URL、音视频等内容在写入时做摘要、嵌入与打标，支持语义相似、BM25 全文与图遍历三种检索方式；标签可声明逆关系成为可导航的边，检索时自动触发常驻查询。通过 CLI 与 MCP 接口对外提供，附带教 agent 反思实践的技能指令。可完全本地运行（MLX/Ollama），也可配置模型 API 或使用托管服务。首次运行向导自动检测已有 API key、本地 Ollama 与 agent 工具并安装钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入时自动摘要、嵌入、打标，支持文本/PDF/HTML/Office/音频/图像
- 边标签机制：标签声明逆关系成为可导航图边（speaker、references 等）
- 语义、BM25、图遍历三种检索，git 提交可被索引为笔记
- 提供 MCP 服务器与多种编码工具集成（Claude Code、VS Code Copilot、LangChain 等）

## 适用场景

- 让 agent 跨会话记住承诺、学习与项目上下文
- 按语义与关系图检索个人或项目笔记、文件与 URL
- 为编码 agent 安装记忆插件与 MCP 服务
- 无 API key 的本地化记忆存储（Ollama/MLX）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L40: keep is designed as a skill for AI agents — a practice, not just a tool. The skill instructions teach agents to ref
> L61: |**Any MCP client**|Stdio server with 3 tools (`keep_flow`, `keep_prompt`, `keep_help`)|
> L78: The first run launches an interactive wizard: it picks up any API keys you have in the environment, detects Ollama 

## 星数曲线

```mermaid
xychart-beta
    title "generalbusiness-ai/keep 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-29", "2026-11-30", "2026-12-11"]
    y-axis "stars" 39 --> 42
    line [41, 40, 41, 41]
```

2026-11-12 41 → 2026-12-11 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `37da58550ae1` · [字段定义](../../DATASET.md)*
