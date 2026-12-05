# NeverSight/NeverD

⭐ 119 · C++ · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**基于 LLVM 的二进制分析与反编译引擎，面向 AI/集成者**

NeverD 是一个原生程序与智能合约的分析与反编译引擎，采用手工编写语义的 1:1 指令级 lifting，支持 PE/ELF/Mach-O/EVM/SBF 格式与 x86-64、AArch64、ARM32、EVM256 等架构，输出 LLVM IR、C、Solidity、Rust 或重写后的二进制。CLI、集成者与 agent 通过 libneverd 的纯 C API 共享同一引擎，输出确定性错误与结构化 JSON。默认严格模式：未覆盖的指令抛出异常而非跳过。首次构建需本地编译 LLVM fork，耗时 30-60 分钟；当前标注 WIP，桌面工作 bench 尚有平台验证未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1:1 指令级 lifting，严格模式下未覆盖指令抛 UnliftedInstruction 而非跳过
- 一条流水线多个出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- 纯 C API（libneverd）供 CLI、集成者与 agent 共享，支持 C/LLVM IR/JSON 结构化输出
- 支持 EVM 150 个操作码反编译为 Solidity、SBF 输出 Rust

## 适用场景

- 恶意软件分析中加载多格式二进制并反编译为 C/伪代码
- EVM/SBF 智能合约字节码的语义还原与源码恢复
- 通过 C API 将二进制分析能力集成到自动化 agent 流程
- 二进制补丁与机器码重写（跳板或原地覆盖）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 96 --> 121
    line [99, 98, 103, 105, 107, 108, 109, 110, 111, 112, 115, 116, 117, 119, 119]
```

2026-11-02 99 → 2026-12-05 119（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e395e87ad7a6` · [字段定义](../../DATASET.md)*
