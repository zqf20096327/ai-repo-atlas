# tirth8205/code-review-graph

⭐ 33,276 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tirth8205/code-review-graph) · [官网](https://code-review-graph.com) · 个人维护

**为 AI 编码工具提供代码库知识图谱与精确审查上下文的本地工具**

本地优先的代码知识图谱工具：用 Tree-sitter 将函数、类、导入、调用与测试解析为持久化 SQLite 图，随 Git hooks 与 watch 模式增量更新（仅重新解析 SHA-256 变化的文件）。通过 MCP server（stdio，30 个工具、5 个提示）向 AI 编码助手返回变更的 blast radius、风险评分与最小文件集合，以减少 token 消耗。一条 install 命令自动为检测到的 AI 工具配置 MCP 入口与钩子，支持 18 个平台；另提供 GitHub Action 在 CI 中生成 PR 审查评论并可作为合并门禁。需 Python 3.11+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 30,128 位贡献者
- 涨星:近 1 天 **+38**(自 20261016 起算)
- 安装:pypi 包 `code-review-graph` 月下载 301,897
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Tree-sitter 解析生成持久 SQLite 代码图谱，增量更新只重解析变更文件
- MCP server 提供 30 个工具，输出 blast radius 与风险评分供助手读取
- 一条 install 命令为 18 个 AI 编码平台配置 MCP 入口与钩子
- 提供 GitHub Action 集成，支持 fail-on-risk 合并门禁

## 适用场景

- 代码审查时让助手只读改动涉及的文件而非整个仓库
- 在 CI 中对每个 PR 输出风险评分与受影响的测试缺口
- 大型仓库中追踪一次修改会波及的调用方与依赖方
- 本地可视化浏览代码库的交互式图谱

## 场景标签

`代码审查` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L34: AI coding tools often read large parts of a codebase again to review one change. `code-review-graph` builds a map o
> L63: `install` sets up only the AI tools it finds: an MCP entry for each, and hooks, skills and a note in the rules file
> L160: code-review-graph serve                           # MCP server (stdio)

## 星数曲线

```mermaid
xychart-beta
    title "tirth8205/code-review-graph 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32879 --> 33312
    line [32915, 32949, 32953, 32961, 32968, 32974, 32995, 33020, 33033, 33041, 33052, 33059, 33072, 33107, 33124, 33137, 33148, 33159, 33182, 33179, 33196, 33209, 33220, 33231, 33249, 33260, 33276]
```

2026-11-25 32,915 → 2026-12-24 33,276（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c9090a9b1573` · [字段定义](../../DATASET.md)*
