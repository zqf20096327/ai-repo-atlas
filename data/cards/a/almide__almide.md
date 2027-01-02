# almide/almide

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/almide/almide) · [官网](https://almide.github.io/docs/) · 组织维护 · 中文 README

**面向 LLM 代码生成的静态类型编程语言，编译器指名修复**

Almide 是一门静态类型编程语言，定位为 AI agent 编写与编辑的代码载体：一份源码直接编译到 WebAssembly，或经 Rust 编译到原生二进制，两目标输出字节一致。核心机制是作者时错误反馈——类型不穷尽、遗漏分支等错误信息附带具体修复建议，供模型下一轮直接采用；附带所有权推断（无 GC）、显式效果传播、内建测试/格式化/检查工具，almide verify 校验 wasm 模块的证书见证。预 1.0 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 错误诊断附带具体修复代码，供模型下一轮采用
- 一份源码编译到原生二进制与 WebAssembly，字节一致
- Perceus 风格所有权推断，无 GC 无生命周期标注
- 内建 test/fmt/check 工具链与自托管标准库

## 适用场景

- 作为 AI agent 生成代码的目标语言
- 需要 wasm 与原生双目标且输出一致的场景
- 为 LLM 提供编译期反馈闭环的编程环境

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: Almide is a statically typed programming language for code that AI agents write and edit. One source compiles direc
> L83: - **Diagnostics that name the fix** — every error carries its location and its context, and a concrete repair where

## 星数曲线

```mermaid
xychart-beta
    title "almide/almide 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-20", "2027-01-02"]
    y-axis "stars" 35 --> 42
    line [36, 39, 41, 41]
```

2026-12-04 36 → 2027-01-02 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5d2dc2e6678c` · [字段定义](../../DATASET.md)*
