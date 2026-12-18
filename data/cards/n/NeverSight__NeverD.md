# NeverSight/NeverD

⭐ 293 · C++ · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**逆向与安全研究者：AI 友好的二进制分析与反编译引擎**

基于 LLVM 的 1:1 指令级提升引擎：手工编写语义，加载 PE/ELF/Mach-O/EVM/SBF 等格式，输出 LLVM IR、C、Rust、Solidity 或重写后的二进制。严格模式默认开启，未实现提升的指令直接报错而非跳过。通过纯 C API 的 libneverd 向 CLI、集成方与 agent 提供同一引擎，输出结构化 C、LLVM IR 与 JSON。构建需本地编译 LLVM fork（首次约 30–60 分钟），另有可选 Qt 桌面工作台，标注为 WIP。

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

- 1:1 指令级提升，严格模式下 UnliftedInstruction 报错而非静默跳过
- 单一管线多出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- 纯 C API（libneverd）供 CLI、集成方与 agent 共用，输出结构化 JSON/IR
- 支持 MIPS、RISC-V、PowerPC 等实验性目标与 Android/iOS 移动分析

## 适用场景

- 将原生二进制或 EVM/SBF 合约反编译为 C/Rust/Solidity
- 对二进制做函数发现、CFG、交叉引用与 diff 等静态分析
- 通过 C API 把反编译能力集成进自动化工具或 agent
- 重写/修补已编译机器码并重新链接可执行文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L120: The optional desktop workbench follows the classic interactive-disassembler layout and shortcuts, with disassembly

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 92 --> 311
    line [110, 111, 112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293]
```

2026-11-19 110 → 2026-12-18 293（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ea89eabb5f6b` · [字段定义](../../DATASET.md)*
