# NeverSight/NeverD

⭐ 119 · C++ · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/NeverSight/NeverD) · 组织维护 · 中文 README

**面向 AI agent 的二进制分析与反编译引擎，基于 LLVM 一对一提升**

NeverD 是围绕指令级 1:1 提升构建的原生程序与智能合约分析/反编译引擎，读取 PE/ELF/Mach-O、EVM 字节码与 Solana SBF ELF，解码后经 Low/Med/High IR 输出 LLVM IR、C、Rust、Solidity 或重写二进制，默认严格模式下未支持的指令抛出异常而非猜测。CLI、集成方与 AI agent 通过纯 C API 使用同一引擎库 libneverd，另提供 C 与 Python SDK。构建需 CMake/Ninja/C++20 编译器，LLVM fork 需本地编译（约 30–60 分钟）或使用预编译包。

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

- 1:1 指令级提升，手写语义，严格模式默认开启
- 一条流水线多出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- 纯 C API 供 CLI、集成方与 AI agent 共用，输出结构化 C/IR/JSON
- 实验性移动端源码恢复：Android APK/DEX→Java，iOS IPA→C/Objective-C/Swift

## 适用场景

- 对 PE/ELF/Mach-O 二进制做反编译与控制流恢复
- 反编译 EVM 智能合约字节码与 Solana SBF 程序
- 让 AI agent 通过 C API 读取结构化分析结果
- Android/iOS 应用做实验性源码恢复

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: NeverD is a native and smart-contract analysis/decompilation engine built around **1:1 instruction-level lifting**.
> L26: CLI tools, integrators, and AI agents use one engine — **`libneverd`** — through a **pure C API**. They do not link
> L33: - **LLM-friendly** — structured C, LLVM IR, and JSON analysis through a pure C API with deterministic errors

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 96 --> 121
    line [99, 98, 103, 105, 107, 108, 109, 110, 111, 112, 115, 116, 117, 119, 119]
```

2026-11-01 99 → 2026-12-04 119（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9514ab007004` · [字段定义](../../DATASET.md)*
