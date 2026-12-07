# sunholo-data/ailang

⭐ 39 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/sunholo-data/ailang) · [官网](http://ailang.sunholo.com/) · 组织维护

**为 AI 编码代理设计的确定性函数式编程语言及 CLI**

AILANG 是一种纯函数式、效应类型的编程语言，定位为 AI 生成代码的确定性执行基底。语言本身支持 Lambda 演算、Hindley-Milner 类型推断、基于能力的效应系统与可重放执行。配套提供 ailang CLI（run/repl/prompt/lsp 子命令）、面向 Claude Code 与 OpenAI Codex 的插件集成，打包技能、MCP 工具（ailang_check/ailang_run 等）与语法指导，供编码代理编写与运行 .ail 代码。安装方式为官方 shell 脚本或手动下载二进制，含 macOS/Linux 预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯函数式、效应类型、能力安全机制（IO/FS/Net/Clock/AI）
- 二进制内置 LSP，一条命令安装 VS Code 扩展
- 为 Claude Code 与 Codex 提供 Bootstrap 插件与 MCP 工具
- CLI 带 repl、prompt 语法指导与 lint/测试工作流

## 适用场景

- 让 AI 编码代理生成可验证、可重放的函数式代码
- 在 VS Code 中获得 .ail 文件的诊断与跳转支持
- 通过 REPL 交互式运行与调试 AILANG 程序

## 场景标签

 · 领域:编程语言/开发者工具

## 证据(README 行号)

> L19: AILANG is a purely functional, effect-typed language designed as a **deterministic execution substrate** for AI-gen
> L25: AILANG is designed to be used by AI coding agents. The
> L27: current language guidance, reusable skills, and local MCP tools for Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "sunholo-data/ailang 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-02", "2026-12-07"]
    y-axis "stars" 34 --> 40
    line [35, 38, 39, 39]
```

2026-11-07 35 → 2026-12-07 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b746dcf4e21e` · [字段定义](../../DATASET.md)*
