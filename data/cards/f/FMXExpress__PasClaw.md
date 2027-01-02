# FMXExpress/PasClaw

⭐ 78 · Pascal · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的个人 AI agent 框架，面向 Delphi/FPC 用户**

以 Delphi Object Pascal 编写、可经 Free Pascal 编译的个人 AI agent：提供命令行助手、工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能与渠道集成。内置约 26 个 provider 目录（覆盖三大协议族）、fallback 链与可选自动路由，工具含沙盒文件读写、shell 执行、网络搜索/抓取、SQLite BM25+本地向量混合记忆检索、子 agent 扇出等。支持 Docker、FPC make 构建（约 4–5 MB 单二进制）与 Delphi 交叉编译，另提供 DOS/Windows XP 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~26 个 provider 目录，覆盖 Anthropic/OpenAI/Gemini 三协议族，SSE 流式
- fallback 链、per-model fallback 与可选离线结构评分 auto-router
- FTS5 BM25 + 本地 MiniLM 向量的混合记忆/会话检索（embedding 不出主机）
- 只读工具并行派发、子 agent 扇出（spawn 系列）与 MCP 工具渐进披露

## 适用场景

- 在 Delphi/FPC 项目中集成 agent 能力
- 本地/容器化部署命令行 agent 助手
- 通过 MCP 与技能扩展 agent 工具集
- 在 DOS/Windows XP 等旧平台上运行 agent 客户端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L71: **Built-in tools** — exposed to the model on every turn:

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 69 --> 79
    line [70, 71, 72, 73, 74, 78, 78]
```

2026-12-04 70 → 2027-01-02 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a879303239f6` · [字段定义](../../DATASET.md)*
