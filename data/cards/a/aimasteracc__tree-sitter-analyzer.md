# aimasteracc/tree-sitter-analyzer

⭐ 62 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aimasteracc/tree-sitter-analyzer) · 个人维护 · 中文 README

**为 AI 编码代理提供本地代码索引与调用图分析的 MCP 服务**

基于 tree-sitter 的跨语言代码分析工具：对 13 种语言源码构建 SQLite+FTS5 本地索引，提供定义/引用/调用链查询、blast radius、A–F 项目健康评级、符号搜索（BM25）与安全编辑门控，通过 8 个 MCP 工具与 CLI（378 个参数）两种入口供编码代理和开发者共用同一查询面。分析在本地进行、无遥测；需 Python 3.10+ 与 uv，经 uvx/uv tool 或 pip 安装，可自动写入 Claude Code/Cursor/VS Code 的 MCP 配置。v1.30.0 移除了 search-content 与 find-and-grep。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具 + 378 参数 CLI，代理与 shell 共用查询面
- 本地构建 SQLite+FTS5 索引，含调用图与跨文件名字解析
- verdict 信封（SAFE/CAUTION/UNSAFE 等）与安全编辑门控
- 附带 tsa-* 技能包（.claude/skills）预置工作流

## 适用场景

- 改函数前查找调用方，改完后确定需跑哪些测试
- 让编码代理查询符号定义、引用与影响范围
- 对项目做 A–F 健康评级与复杂度/死代码检查
- 重构前用 miswire-audit 检查跨语言命名冲突

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Tree-sitter Analyzer (TSA) gives developers and coding agents a local index of definitions, references and calls. Us
> L93: See **Supported Agents**. Most clients want this MCP server entry:
> L119: * **Layered safety.** `edit action=safe` + `edit action=guard` + constraint DSL + `edit action=impact` + verdict e

## 星数曲线

```mermaid
xychart-beta
    title "aimasteracc/tree-sitter-analyzer 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-12-04 61 → 2027-01-02 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `81bdf5383ccb` · [字段定义](../../DATASET.md)*
