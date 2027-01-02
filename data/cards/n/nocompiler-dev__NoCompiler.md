# nocompiler-dev/NoCompiler

⭐ 255 · Lean · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/nocompiler-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**让 AI agent 直接编辑优化编译产物并用 Lean 4 证明正确性**

类型化汇编框架：将 C/C++/Rust 编译为带函数签名、内存权限与循环不变量的类型化汇编，供 AI agent 直接编辑机器码做优化；每次改写可在 Lean 4 中证明内存安全与函数等价，以缩小可信计算基。支持 RISC-V RV64、AArch64 与 Thumb-2，提供反汇编/反编译/ELF、PE、Mach-O 分析的 CLI 工具集，基准测试覆盖选定的内核与工作负载。安装方式为 shell 脚本、Cargo 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C/C++/Rust 编译为类型化汇编的可验证编译目标
- Lean 4 形式化证明内存安全与函数等价
- 反汇编、反编译与 ELF/PE/Mach-O 二进制分析的 CLI
- 架构支持矩阵覆盖 RV64、AArch64、Thumb-2

## 适用场景

- 让 AI agent 对已有二进制做机器码级优化
- 对 AI 生成的机器码改写给出形式化正确性证明
- 逆向分析 ELF/PE/Mach-O 二进制并生成类型化汇编

## 场景标签

 · 领域:编译器/形式化验证工具链

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework that enables AI agents to directly edit and optimize compiled binaries, wit
> L18: - **Formally verification in Lean 4:** Prove the correctness of binaries edited and optimized by AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "nocompiler-dev/NoCompiler 星数(近 17 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 166 --> 262
    line [174, 175, 182, 183, 187, 189, 191, 192, 200, 237, 246, 249, 250, 253, 254, 253, 253]
```

2026-12-12 174 → 2027-01-02 253（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `78ed352148ff` · [字段定义](../../DATASET.md)*
