# thoufeeque22/zeroburn

⭐ 16 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/thoufeeque22/zeroburn) · [官网](https://directly.social) · 组织维护

**降低 AI 编码编排 token 开销的编排器，面向多 agent 编码工作流**

ZeroBurn 是一套透明脚本、钩子与本地模型辅助工具，安装到 Git 仓库的 .agents/ 目录，用于削减多 agent 编码流程中的上下文 token 消耗。机制包括：测试/规则输出的单行摘要替代完整日志、本地 SQLite/AST 代码图索引替代 find/grep 探索、0-token Python AST/权限/作用域确定性检查、本地 Ollama 生成失败诊断与 diff 审计、文件锁防止并行子 agent 冲突编辑。前置要求 Node.js 18+ 与任意 Git 仓库，本地 Ollama 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 PreToolUse 钩子自动改写 vitest/eslint/tsc 等命令为单行摘要输出
- 本地 SQLite/AST 符号索引在构造子 agent 提示前查询，读取时对文件系统做实时校验
- 两级审计：确定性 Python 规则+本地 Ollama 预筛，云模型做最终裁决
- JSON 文件锁防止并行子 agent 同时编辑同一文件

## 适用场景

- 在 Claude/Gemini/Cursor 等编码 agent 工作流中削减多文件任务的单据 token 消耗
- 用本地 Ollama 模型做测试失败诊断与 diff 审计以节省云配额
- 并行多 agent 开发时避免子 agent 编辑冲突
- 压缩冗长测试日志与规则文档的上下文占用

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Cut AI coding-agent orchestration & tooling token overhead by 70–98% — and end-to-end multi-file ticket tokens b
> L99: Instead of relying on proprietary agent runtimes or buzzwords, ZeroBurn is a set of transparent scripts, hooks, and

## 星数曲线

```mermaid
xychart-beta
    title "thoufeeque22/zeroburn 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-11-28 10 → 2026-12-27 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `16d3d8166313` · [字段定义](../../DATASET.md)*
