# NeverSight/NeverD

⭐ 241 · C++ · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**给逆向工程师与 AI agent 的二进制分析与反编译引擎**

基于 LLVM 的 1:1 指令级提升引擎，加载 PE/ELF/Mach-O/EVM/SBF 格式，输出 LLVM IR、C、Solidity、Rust 或重写后的二进制；指令语义为手工编写以保留可观察行为，未命中 lifter 时严格报错而非猜测。提供统一 CLI、libneverd 纯 C API、Python 插件 SDK 与可选桌面工作台；支持函数发现、CFG/调用图、交叉引用、二进制 diff、补丁重写与 Android/iOS 实验性反编译。采用 AGPL-3.0，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:1 指令级提升，严格模式下未提升指令抛出 UnliftedInstruction 而非跳过
- 一条流水线多种出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- CLI、集成方与 agent 共享 libneverd 纯 C API，输出结构化 C/LLVM IR/JSON
- 覆盖 EVM 全部 150 个操作码与 Solana SBF v0–v4

## 适用场景

- 把原生二进制或 EVM/SBF 程序反编译为可读源码
- 对二进制做函数发现、CFG、交叉引用与 diff 分析
- 为 agent/集成工具提供反编译与补丁能力的 C API 接入
- 通过 patch 命令重写机器码并重链可执行文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 99 --> 224
    line [109, 110, 111, 112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214]
```

2026-11-17 109 → 2026-12-16 214（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6449aa1f6b5c` · [字段定义](../../DATASET.md)*
