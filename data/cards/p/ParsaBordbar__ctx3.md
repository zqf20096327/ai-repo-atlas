# ParsaBordbar/ctx3

⭐ 25 · Go · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ParsaBordbar/ctx3) · 个人维护

**为开发者和 LLM 生成代码库结构化分析的 Go CLI 工具**

单个 Go 二进制的代码分析 CLI，无需配置：指向任意代码目录即可输出符号索引、调用图、反向调用图（变更影响面）、任务级上下文摘要，并可将仓库打包为单个面向模型的文件，各输出支持 token 预算裁剪。精确解析 Go（go/parser），TypeScript/Python/Rust/Java/Ruby 按声明模式匹配，不要求代码可编译。输出可发为 Claude Code 技能或经 MCP 以工具形式提供；含 AGENTS.md/CLAUDE.md 脚手架生成。通过安装脚本或 go install 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符号索引、调用图与反向调用影响分析（Go 精确解析，多语言按声明模式匹配）
- 将仓库打包为单个 AI 友好文件，支持 token 预算与二进制文件处理选项
- 分析结果可导出为 Claude Code 技能或经 MCP 提供为实时工具
- 生成确定性 AGENTS.md / CLAUDE.md 编码 agent 脚手架

## 适用场景

- 让 LLM 或编码 agent 快速理解陌生代码库的结构
- 修改前查看某函数被哪些调用方依赖的影响面
- 把整个仓库打包成单个文件交给模型分析
- 在 CI 中守护代码结构或生成 agent 上下文文件

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L11:  Read a repo the way an LLM needs it.
> L13: **ctx3** is one Go binary, no config. Point it at any checkout and get the symbol index, the call graph, what a cha
> L51: |`mcp`|Serve the analysis as live MCP tools over stdio|

## 星数曲线

```mermaid
xychart-beta
    title "ParsaBordbar/ctx3 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21 --> 26
    line [22, 24, 25, 25]
```

2026-11-25 22 → 2026-12-24 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `89930be07b0f` · [字段定义](../../DATASET.md)*
