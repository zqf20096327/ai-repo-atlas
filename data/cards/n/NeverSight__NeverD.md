# NeverSight/NeverD

⭐ 293 · C++ · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NeverSight/NeverD) · 组织维护 · 中文 README

**安全研究者与逆向工程师的 AI 友好二进制反编译引擎**

基于 LLVM 的本地与智能合约二进制分析及反编译引擎，采用逐指令手写语义的 1:1 lifting，加载 PE/ELF/Mach-O/EVM/SBF 后输出 LLVM IR、C、Rust 或 Solidity，并支持重写二进制（patch）。默认严格模式，未实现 lift 的指令抛错而非跳过。通过 libneverd 的纯 C API 同时服务 CLI、集成方与 agent，输出结构化 C/LLVM IR/JSON。以源码构建分发（首次构建需编译 LLVM fork，约 30–60 分钟），AGPL-3.0 许可，标注 WIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1:1 指令级 lifting，语义手写，未覆盖指令抛 UnliftedInstruction
- 一条流水线多出口：lift→IR、decompile→C/Solidity/Rust、patch→重写二进制
- 纯 C API（libneverd）供 CLI、集成方与 agent 共用，输出结构化 JSON/IR
- 支持 Android/iOS 移动目标与 Unicorn/KVM 等访客执行

## 适用场景

- 恶意软件分析（README 限定此安全用途）
- EVM/Solana 智能合约字节码反编译为 Solidity/C/Rust
- 通过 C/Python SDK 将反编译能力集成到 agent 工作流
- 修复并重写二进制机器码

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 96 --> 254
    line [109, 110, 111, 112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241]
```

2026-11-18 109 → 2026-12-17 241（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7f5cb1a4eb5a` · [字段定义](../../DATASET.md)*
