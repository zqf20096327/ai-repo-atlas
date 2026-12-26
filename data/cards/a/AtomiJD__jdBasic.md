# AtomiJD/jdBasic

⭐ 20 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AtomiJD/jdBasic) · [官网](https://www.jdbasic.org) · 个人维护

**面向开发者与爱好者的可热改 BASIC 解释器/编译器，内置 MCP 供 AI 协作编程**

jdBasic 是带字节码 VM 与 APL 式数组运算的 BASIC 解释器，支持 2D/3D 图形（SDL3/OpenGL）、物理（Jolt）、Win32 窗体、音乐序列器，并可通过 LLVM 将脚本编译为独立 .exe。运行中的程序可被暂停修改（人工或 AI agent）：内置 MCP 服务器（jdbasic --mcp）让 Claude Code、Cursor、Cline 等客户端在不重启的情况下检查和改写程序；另内置 llama.cpp 跑本地 LLM 与 ONNX Runtime 跑 ML 模型。提供浏览器版、Windows 安装包与 Linux/macOS 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，AI agent 可在程序运行中检查并热替换 SUB 而不重启
- APL 风格数组运算（IOTA/SCAN/GRADE/SVD/FFT），基于 Eigen 的线性代数与 DSP
- LLVM 原生编译器可将脚本编译为独立 .exe，附带 VS Code 扩展与可视化窗体设计器
- 内置 llama.cpp 本地 LLM 与 ONNX Runtime 模型运行

## 适用场景

- 与 Claude Code 等 MCP 客户端协作编程，运行中即时修改游戏逻辑
- 编写 2D/3D 游戏和实时渲染的动画短片
- 用 Win32 窗体构建桌面工具并编译为独立 .exe
- 在程序内直接调用本地 LLM 与 ML 模型

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L15: jdBasic is a BASIC interpreter with a bytecode VM and APL-style arrays.
> L17: Programs can be compiled to a native `.exe`, and an MCP server lets an AI
> L163: - llama.cpp for local LLMs, ONNX Runtime for ML models

## 星数曲线

```mermaid
xychart-beta
    title "AtomiJD/jdBasic 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `01cc81300720` · [字段定义](../../DATASET.md)*
