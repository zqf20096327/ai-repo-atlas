# Elfonie/TypePatchLLM

⭐ 228 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Elfonie/TypePatchLLM) · [官网](https://huggingface.co/Elfonie/typepatch-lfm3-1.7b-v1) · 个人维护

**逆向工程师用本地 LLM 在 Ghidra 恢复剥离二进制的 C/C++ 类型**

面向 Ghidra 逆向工作流的类型恢复工具：插件提取反编译代码、内存访问与调用关系，静态证据标记器抽取指针/API/vtable 线索，本地 1.7B 模型（1.16 GiB 量化权重）生成锁定到观测偏移的约束 JSON patch，跨函数两遍插值合并结构体。支持 x64/x86/ARM/MIPS/PowerPC/RISC-V 与 Rust。通过 MCP 可从编程 agent 查询已保存的结构体；推理无需 API key 或云端。需要 Python 3.12+、Ghidra 12.2 与 llama-server；模型权重许可证与源码（MIT）不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 1.7B 量化模型执行类型/指针/vtable 恢复，无需 API key
- Ghidra 插件右键应用结构体，Sweep & Stitch 跨函数恢复共享结构
- MCP server 暴露四工具，供编程 agent 查询保存的结构体
- 覆盖 x64 至 RISC-V 等多架构，附带基准测试与置信度阈值机制

## 适用场景

- 在 Ghidra 中恢复被剥离二进制的函数参数与结构体字段
- 通过编程 agent 查询和追踪二进制中结构体的使用位置
- 离线环境下做本地二进制分析而不上传代码

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: TypePatch turns stripped binaries into C structs you can inspect in Ghidra or query from your coding agent over MCP.
> L45: You need **Python 3.12+**, **Ghidra 12.2** with **JDK 25**, and llama.cpp with `llama-server` on your `PATH` (or se
> L106: The Ghidra plugin extracts decompiled code, memory accesses, and call relationships. A deterministic static eviden

## 星数曲线

```mermaid
xychart-beta
    title "Elfonie/TypePatchLLM 星数(近 18 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 249
    line [6, 76, 122, 154, 158, 186, 201, 205, 207, 209, 214, 217, 218, 221, 225, 226, 227, 227]
```

2026-12-13 6 → 2027-01-02 227（+221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3b53d9cfb98e` · [字段定义](../../DATASET.md)*
