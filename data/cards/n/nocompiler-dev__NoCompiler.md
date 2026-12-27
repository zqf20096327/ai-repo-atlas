# nocompiler-dev/NoCompiler

⭐ 250 · Lean · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/nocompiler-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**供 AI agent 直接编辑优化机器码并在 Lean 4 中形式化验证的类型化汇编框架**

NoCompiler 提供类型化汇编（带函数签名、内存权限与循环不变式）、二进制分析工具（反汇编/反编译/ELF、PE、Mach-O 差分）以及从 C/C++/Rust 生成的可验证编译目标。核心机制是用 Lean 4 证明 AI agent 编辑后的机器码满足内存安全与功能等价，并将可信基最小化为 Lean 内核与形式语义。支持 RISC-V RV64、AArch64 与 Thumb-2，通过 CLI 或 Cargo 安装。等价性验证在 Thumb-2 上仅部分完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 对机器码的改写可由 Lean 4 证明内存安全与功能等价
- 支持 RISC-V RV64、AArch64、Thumb-2 三种架构的类型化汇编
- 反汇编/反编译/差分分析 ELF、PE、Mach-O 二进制
- 基准测试中 AI 改写相对 Clang -O3 估计最多减少 62% 周期数并经 Lean 4 等价证明

## 适用场景

- 让 AI agent 在机器码层发现并应用编译器未做的优化，同时保持可证明的正确性
- 对 musl 等库的编译产物做内存安全验证
- 反汇编并分析现成二进制文件
- 以类型化汇编作为 C/C++/Rust 的可验证编译目标

## 场景标签

 · 领域:编译器/形式化验证工具

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework that enables AI agents to directly edit and optimize compiled binaries, wit
> L16: - **Binary analysis toolkit**: Disassemble, decompile, and analyze existing binaries.
> L99: **Machine-Code Equivalence & AI-Driven Optimization:** AI agents can optimize machine code beyond `-O3`, cutting es

## 星数曲线

```mermaid
xychart-beta
    title "nocompiler-dev/NoCompiler 星数(近 12 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 167 --> 256
    line [174, 175, 182, 183, 187, 189, 191, 192, 200, 237, 246, 249]
```

2026-12-12 174 → 2026-12-27 249（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `330ede4c25ad` · [字段定义](../../DATASET.md)*
