# Nextmind-srl/dens-lang

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Nextmind-srl/dens-lang) · 组织维护

**面向 AI agent 编写的宏语言，转译为 Go 运行**

一种为 AI agent 编写而设计的宏语言，转译为 gofmt 格式的惯用 Go 代码，无需安装运行时库（helper 以普通 Go 形式生成到程序自身包中）。将 HTTP 路由、类型化 SQL QUERY/STORE、带校验的结构体、状态机、事务、有界 worker 池等后端模式封装为一行式构造。提供 go install 安装的 CLI（dens build/check/context），当前 v0.9 RC 仍使用 regex/启发式转译器，parser-v2 分支开发新的 AST 转译器。README 附带针对 Claude/Gemini 等模型的盲测与维护基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一行式构造覆盖 HTTP/SQL/状态机/事务/worker 池等后端模式
- 转译为无运行时依赖的 gofmt 格式 Go，可用 go build 直接构建
- 提供面向 LLM 的模块化手册（core/http/sql/fsm/concurrency 模块）
- dens context 可按符号提取编辑所需的最小子图

## 适用场景

- 让 AI agent 从手册生成后端 REST API 代码
- 需要单二进制 Go 运行时的后端服务开发
- 通过状态机与事务构造约束 agent 生成代码的合法性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Dens is a macro language designed to be written by AI agents.** It gives you the compactness of Python with the ru
> L5: Dens transpiles to idiomatic, `gofmt`-formatted **Go** with no runtime library to install (the few helpers a program
> L118: - **Modular LLM Manual:** docs/manual/core.md (`+ http.md, sql.md, fsm.md, concurrency.md`) and docs/HELPDEV.md

## 星数曲线

```mermaid
xychart-beta
    title "Nextmind-srl/dens-lang 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1e4566509903` · [字段定义](../../DATASET.md)*
