# almide/almide

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/almide/almide) · [官网](https://almide.github.io/docs/) · 个人维护 · 中文 README

**为 LLM 写代码设计的静态类型编程语言，报错即给出修复**

Almide 是一门静态类型编程语言，面向 AI agent 编写和编辑的代码。单一源码可直接编译到 WebAssembly，也可经 Rust 编译为原生二进制，两种构建输出字节一致。核心机制是作者时编译诊断：类型不匹配、match 缺分支等错误在编译期报出，且诊断信息附带具体修复写法，供模型下一轮直接采用。附带 almidetest/fmt/check 工具、自托管标准库，安装脚本校验 SHA-256 与 Sigstore 证明。项目状态为 pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 错误诊断附带具体修复代码，供模型下一轮采用
- 一份源码编译到原生二进制与 WebAssembly，输出字节一致
- almide verify 基于 SHA-256 校验 wasm 模块的所属权/越界/能力证明
- 内置 test/fmt/check 工具与 Perceus 风格所有权推断（无 GC）

## 适用场景

- 让 AI agent 生成或修改 Almide 代码并在编译期获得可执行的修复提示
- 需要同时产出原生二进制和 WebAssembly 的程序
- 以 contracts 与 verify 机制核验发布产物的行为一致性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: Almide is a statically typed programming language for code that AI agents write and edit. One source compiles direc
> L3:  When the model is wrong, the compiler names the fix.
> L83: - **Diagnostics that name the fix** — every error carries its location and its context, and a concrete repair where

## 星数曲线

```mermaid
xychart-beta
    title "almide/almide 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-20", "2026-12-24"]
    y-axis "stars" 35 --> 42
    line [36, 39, 41, 41]
```

2026-11-25 36 → 2026-12-24 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7a89eb8c46f9` · [字段定义](../../DATASET.md)*
