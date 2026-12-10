# fadiuniv1/contextpack

⭐ 4 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/fadiuniv1/contextpack) · [官网](https://github.com/fadiuniv1/contextpack) · 个人维护

**给开发者把仓库打包成 token 预算内 Markdown 文件的 CLI 工具**

一个 Node.js CLI 与 JavaScript 库：遍历仓库、遵循 .gitignore、按文件重要性排序、脱敏常见密钥、预留问题与回答的空间（默认 12%，上限 4000 token），并按 token 预算生成单个 Markdown/纯文本/JSON 文档；超预算大文件转为结构大纲而非截断。支持 --focus/--include/--exclude glob、--task 关键词加权、--diff 变更文件打包、8k/32k/128k/200k 模型预设、--auto 自动选规模，以及可复现输出（--no-date）。token 计数为本地启发式估算，±15%，不调用 API。另附 SKILL.md 技能与 stdio MCP 服务器（pack_context/pack_overview）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地生成，无需 API key、无上传、零运行时依赖
- 预留 headroom、单文件 25% 上限、超限文件输出结构大纲
- --diff 模式打包与 HEAD/分支的变更文件，适配代码评审
- 默认脱敏 API_KEY/AWS/GitHub token/JWT/私钥，--strict-redact 命中即退出码 3

## 适用场景

- 把项目代码粘贴给 LLM 或编程 agent 前压缩上下文
- 代码评审时只打包相对某分支的变更文件
- 为不同上下文窗口的模型选择对应 token 预算预设
- 作为 MCP 服务器让 agent 在读多个文件前先获取紧凑上下文

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Pack a repository into a token-budgeted Markdown file you can paste into any LLM or coding agent.**
> L24: contextpack does that work locally. It walks the tree, respects .gitignore, ranks files by usefulness, redacts comm
> L9: No API keys. No uploads. No runtime dependencies. One command.

## 星数曲线

```mermaid
xychart-beta
    title "fadiuniv1/contextpack 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-10 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `ef056db192e7` · [字段定义](../../DATASET.md)*
