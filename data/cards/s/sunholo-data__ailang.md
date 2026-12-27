# sunholo-data/ailang

⭐ 39 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sunholo-data/ailang) · [官网](http://ailang.sunholo.com/) · 组织维护

**面向 AI 编码 agent 的确定性函数式编程语言与运行时**

AILANG 是一门纯函数式、效应类型的编程语言，定位为 AI 生成代码的确定性执行基底，每个构造具确定性语义并可验证与序列化。提供 CLI（运行器、REPL、LSP）、MCP 工具与面向 Claude Code 和 OpenAI Codex 的插件包（Bootstrap），内置 Z3 检查的 requires/ensures 契约与内联测试；另发布经编译器与 Z3 验证数据微调的开源权重模型供本地运行。采用 curl 安装脚本或手动下载二进制安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯函数式 + Hindley-Milner 类型推断 + 能力型效应系统（IO/FS/Net/Clock/AI）
- 面向 Claude Code / Codex 的插件包，含 MCP 工具（ailang_check/run/eval 等）
- 发布 Apache 2.0 微调开源模型（AILANG 12B 等）供 Ollama/MLX 本地运行
- 二进制内置 LSP 并支持 VS Code 一键安装

## 适用场景

- 让 Claude Code/Codex 等 agent 编写并运行 AILANG 代码
- 需要可重放、确定性语义的 AI 生成代码执行环境
- 本地运行其发布的开源权重模型编写 AILANG

## 场景标签

 · 领域:编程语言/AI 开发工具

## 证据(README 行号)

> L19: AILANG is a purely functional, effect-typed language designed as a **deterministic execution substrate** for AI-gen
> L25: AILANG is designed to be used by AI coding agents. The
> L94: - **MCP tools** - `ailang_prompt`, `ailang_check`, `ailang_run`, `ailang_builtins`, `ailang_eval`

## 星数曲线

```mermaid
xychart-beta
    title "sunholo-data/ailang 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 39, 39]
```

2026-11-28 38 → 2026-12-27 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d97f418a5204` · [字段定义](../../DATASET.md)*
