# ningengit/il2cppStudio

⭐ 46 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ningengit/il2cppStudio) · 个人维护

**面向 Unity IL2CPP 二进制的纯 C# 反编译与分析套件**

针对 IL2CPP 构建的 Unity 游戏（原生代码剥离托管 DLL 后常规 .NET 反编译器无法读取的场景），将解包、解析 global-metadata.dat、原生指令提升回 CIL 并反编译为可编译 C# 的流程整合为单一工具。支持 CLI 无头运行与 Avalonia GUI，覆盖 Windows/Linux/Android/WebGL/PS4/Switch 等目标；内置 stdio MCP 服务器供 AI 编码代理调用搜索类型、检查元数据与反编译方法。作者自述为 vibe-coded 且仍在开发中，输出在部分边缘情况可能不完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 6 个纯托管 C# 提升器（x86/x64/ARMv7/ARM64/Wasm32/asm.js），无原生依赖
- 一站式加载多平台归档：.apk/.xapk/.ipa/.nsp/.pkg/WebGL 构建
- 内置 stdio MCP 服务器，支持 Claude Desktop/Claude Code/Cursor/Antigravity 接入
- 元数据版本覆盖 v16–v112（Unity 5.3–7000.0）

## 适用场景

- 对 Unity IL2CPP 游戏做 mod 制作与兼容性研究
- 恢复自己丢失源码的编译产物
- 通过 MCP 让 AI 代理检索类型与反编译方法
- 跨 PC/移动/WebGL/主机目标分析构建产物

## 场景标签

 · 领域:逆向工程/开发工具

## 证据(README 行号)

> L3: **Il2CppStudio** is a fast, 100% MIT-licensed, pure-C# decompiler and binary analysis suite built specifically for *
> L17: - **AI-Assisted Reverse Engineering:** Run Il2CppStudio headlessly via CLI or its built-in **MCP server** so AI cod
> L80: `Il2CppStudio.Cli` includes a built-in stdio MCP server (JSON-RPC 2.0 over `stdin`/`stdout`, with diagnostics stric

## 星数曲线

```mermaid
xychart-beta
    title "ningengit/il2cppStudio 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 49
    line [8, 16, 21, 24, 25, 26, 28, 30, 31, 33, 34, 35, 37, 38, 39, 42, 44, 46, 46]
```

2026-12-02 8 → 2026-12-31 46（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c84746198ab0` · [字段定义](../../DATASET.md)*
