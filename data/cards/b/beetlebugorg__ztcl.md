# beetlebugorg/ztcl

⭐ 10 · Zig · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/beetlebugorg/ztcl) · [官网](https://beetlebug.org/ztcl/) · 个人维护

**沙箱化 Tcl 解释器，面向 AI 时代的脚本语言运行时**

用 Zig 编写的 Tcl 解释器，含 x86-64 与 arm64 的 JIT、内置张量运算、默认沙箱（脚本无文件/网络/进程访问，须显式开启能力）及计算与内存限额。支持编译为静态原生二进制、WebAssembly 与 WASI，可从 Zig/C/JavaScript 嵌入脚本，`ztcl::agent` 可在隔离线程中运行 LLM agent 循环，`ztcl debug` 提供 MCP 工具。处于 beta/experimental 状态，通过 Tcl 8.6 测试套件的 38,054/47,133 项，尚非 drop-in 替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- x86-64 与 arm64 的 JIT 编译，兼容 Tcl 8.6/9.1 脚本
- 默认沙箱：能力开关、精确的计算与内存限额
- 线程可运行于 microVM（KVM/Virtualization.framework/Windows Hypervisor Platform）
- 内置 TLS 1.3、HTTP/2、JSON、PDF 与张量，单个静态二进制分发

## 适用场景

- 安全运行 AI agent 生成的脚本代码
- 为应用提供内嵌脚本与插件能力
- 编译静态单文件命令行工具
- 在沙箱中运行小语言模型与张量运算

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # ztcl
> L17: It's a fresh Tcl interpreter written in Zig, with a JIT for the hot paths. Nothing touches your files, network, or 
> L28: - **Designed with AI in mind.** `ztcl::agent` runs an LLM agent loop in an isolated thread with tools that are Tcl 

## 星数曲线

```mermaid
xychart-beta
    title "beetlebugorg/ztcl 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 7, 8, 9, 10, 10]
```

2026-12-05 4 → 2026-12-23 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3613d13a2d72` · [字段定义](../../DATASET.md)*
