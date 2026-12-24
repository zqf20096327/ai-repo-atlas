# AtomiJD/jdBasic

⭐ 20 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AtomiJD/jdBasic) · [官网](https://www.jdbasic.org) · 个人维护

**支持运行中热改与 AI agent 协作编程的 BASIC 解释器**

带字节码 VM 与 APL 风格数组运算的 BASIC 解释器：内置 2D/3D 图形（SDL3/OpenGL）、物理（Jolt）、Win32 窗体、音频音序器、SQLite 与 HTTP，可经 LLVM 编译为独立 .exe。通过 `--mcp` 启动内置 MCP 服务器，AI agent 可在程序运行中检查、修改变量并热替换 SUB；llama.cpp/ONNX Runtime 支持在程序内运行本地模型。Windows/Linux/macOS 提供预编译包，浏览器版免安装。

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

- MCP 服务器允许 AI agent 暂停运行中程序、修改变量并热替换 SUB 后恢复
- APL 式数组运算：IOTA/SCAN/OUTER/GRADE/SVD/FFT 作用于整组数组
- LLVM 原生编译为独立 .exe，支持 Win32 窗体与可视设计器
- llama.cpp 与 ONNX Runtime 内置，可运行本地 LLM 与 ML 模型

## 适用场景

- 与 AI agent 结对：让 Claude 在游戏运行中直接改代码
- 用数组写法替代循环做数值计算
- 把脚本编译成 Windows 桌面工具
- 写 2D/3D 游戏与实时渲染影片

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
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ec71f1b11531` · [字段定义](../../DATASET.md)*
