# NeverSight/NeverD

⭐ 574 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**基于 LLVM 的二进制分析与反编译引擎，面向 AI 集成**

基于 1:1 指令级 lifting 的原生程序与智能合约分析反编译引擎，读取 PE/ELF/Mach-O、EVM 字节码与 Solana SBF 程序，生成 LLVM IR、C、Rust、Solidity 或重写后的二进制。通过纯 C API 暴露引擎 libneverd，供 CLI、集成方与 agent 共用，输出结构化 C、LLVM IR 与 JSON。提供独立 CLI 安装脚本、CMake 源码构建（首次构建需编译 LLVM fork）与可选桌面工作台。项目标注 WIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 PE/ELF/Mach-O/EVM/SBF，输出 LLVM IR、C、Rust、Solidity 或重写二进制
- 纯 C API 的 libneverd 引擎供 CLI、集成方与 agent 共用，输出结构化 JSON
- 支持 x86-64/i386/AArch64/ARM32 及 MIPS、RISC-V、PowerPC、EVM 等扩展目标
- 可选桌面工作台提供反汇编、伪代码、IR、十六进制视图与 11 种 UI 语言

## 适用场景

- 分析恶意软件或智能合约字节码并得到可重编译的 C/Rust/Solidity 源码
- 让 AI agent 通过 C API/CLI 集成调用二进制分析与反编译能力
- 重写与修补 PE/ELF/Mach-O 二进制的机器码
- 恢复 Python、Lua、Java、Android/iOS 应用的源码表示

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 70 --> 617
    line [115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572]
```

2026-11-27 115 → 2026-12-26 572（+457）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3fc5c97e4061` · [字段定义](../../DATASET.md)*
