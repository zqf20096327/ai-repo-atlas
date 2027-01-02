# NeverSight/NeverD

⭐ 590 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护

**面向 AI 与逆向工程者的多格式二进制反编译引擎**

基于 LLVM 的 1:1 指令级提升引擎，加载 PE/ELF/Mach-O/EVM/Solana SBF 等格式，输出 LLVM IR、C、Rust、Solidity 或改写后的二进制；语义手工编写并对未覆盖指令抛错以保证行为可观察。通过纯 C API（libneverd）供 CLI、集成方与 agent 共用同一引擎，附 C 与 Python SDK、插件、签名库及可选 Qt 桌面工作台。源码构建需编译 LLVM 子模块（30–60 分钟），另提供独立 CLI 安装脚本与 ZIP 安装包；AGPL-3.0 许可，标注 WIP。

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

- 1:1 指令级提升，严格模式对未提升指令抛 UnliftedInstruction
- 单一管线多出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→改写二进制
- 纯 C API 与结构化 JSON 输出，供 CLI、集成方与 agent 共用 libneverd
- 安装后附离线 SKILL.md 供 AI 助手读取使用

## 适用场景

- 分析恶意软件或 Claude Code 等客户端的安全性
- 将 EVM 字节码反编译为 Solidity、SBF 反编译为 Rust
- 为 ARM32/x86-64/AArch64 等多架构二进制生成 LLVM IR 或 C 代码
- 让 AI agent 通过 C API/CLI 集成二进制分析能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 637
    line [119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572, 574, 577, 580, 585, 590, 590]
```

2026-12-04 119 → 2027-01-02 590（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `052606eb5a63` · [字段定义](../../DATASET.md)*
