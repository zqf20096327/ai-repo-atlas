# bgauryy/octocode

⭐ 979 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bgauryy/octocode) · [官网](https://octocode.ai/) · 组织维护

**面向 AI agent 的代码研究工具集（MCP/CLI），带出处的代码问答**

Octocode 以 npm 包同时提供 MCP 服务器与 CLI，共 17 个工具：本地代码检索（structureSearch/localSearch/localFetch）、符号级 AST/LSP 搜索、GitHub 代码与历史查询、包元数据解析、依赖图构建查询、安全通告检查，以及按语义回答问题的 clasify。定位是给编码 agent 通过 MCP 接入或开发者在终端使用，回答引用具体文件与行号。需 Node.js 24.15+；GitHub 代码搜索与私有仓库需登录；语义分类需配置 provider key。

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

## 能力要点

- 17 个工具统一以 MCP 与 CLI 两种接口提供，同名同 JSON 输入
- 回答附带出处：文件、行号、commit、PR 或补丁可逐步追查
- 支持依赖图快照查询 importers/循环/影响面
- 提供约 20 个捆绑技能（研究、调试、PR 评审等）可一键安装到 Codex 项目

## 适用场景

- 让编码 agent 追踪函数调用方并读取出处行
- 检查依赖版本是否受安全通告影响
- 定位引入某行为的具体 commit 与 PR

## 场景标签

`编码 Agent` `代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L11: Octocode helps you answer questions about code and show where the answer came from. Trace a caller to its source li
> L17: One npm package, `octocode-mcp`, is both the MCP server and the CLI: an MCP client runs it bare, and `npx -y octoco
> L51: **17 tools.** With default settings you get 7 tools over MCP and 14 in the CLI. Set `OCTOCODE_ENABLE_LOCAL=true` in

## 星数曲线

```mermaid
xychart-beta
    title "bgauryy/octocode 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 955 --> 979
    line [957, 958, 959, 961, 962, 963, 965, 967, 966, 967, 968, 969, 971, 972, 973, 976, 977, 977]
```

2026-11-08 957 → 2026-12-08 977（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `80430dffb6f1` · [字段定义](../../DATASET.md)*
