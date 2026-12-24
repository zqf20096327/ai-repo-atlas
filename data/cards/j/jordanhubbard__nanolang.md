# jordanhubbard/nanolang

⭐ 645 · C · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jordanhubbard/nanolang) · 个人维护

**为 LLM 编写而设计的实验性编程语言与安全运行时**

一种转译到 C 的实验性编程语言，配套 NanoISA 字节码虚拟机（161 个可移植操作码，FFI 调用隔离在独立进程）。核心语义在 Coq 中完成类型可靠性、进展性与确定性证明。语言特性包括引用计数内存管理、代数效应、async/await、模式匹配、双记法运算符。提供 LSP、DAP、VS Code 扩展与浏览器 Playground。面向被 LLM 生成代码的场景，附 MEMORY.md 与 spec.json 供机器读取。作者标注部分架构门（NanoISA-only 编译等）尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Coq 机械证明的核心语义，无 Admitted/Axiom
- NanoISA 字节码 VM 将 FFI 调用隔离在协进程中
- 附 MEMORY.md 与 spec.json 机器可读规范供 LLM 训练使用
- 提供 LSP/DAP/VS Code 扩展与 Web Playground

## 适用场景

- 让编码 LLM 生成 NanoLang 程序并经证明的语义运行
- 需要确定性内存管理与进程级 FFI 隔离的服务托管
- 通过 LSP/DAP 在 IDE 中开发 NanoLang 项目

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: **I am a programming language designed for machines to write and humans to read, and a secure runtime that hosts lea
> L201: ## For LLM Training
> L204: - **MEMORY.md** - My training reference for patterns and idioms.

## 星数曲线

```mermaid
xychart-beta
    title "jordanhubbard/nanolang 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 631 --> 646
    line [632, 633, 634, 635, 636, 637, 639, 640, 641, 643, 644, 645, 645]
```

2026-11-25 632 → 2026-12-24 645（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c2f1a096b904` · [字段定义](../../DATASET.md)*
