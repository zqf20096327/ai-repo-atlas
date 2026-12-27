# ningengit/il2cppStudio

⭐ 44 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ningengit/il2cppStudio) · 个人维护

**Unity IL2CPP 二进制的纯 C# 反编译与分析套件**

针对 IL2CPP 后端编译的 Unity 游戏构建的 C# 反编译与二进制分析套件：解析 global-metadata.dat、将 x86/x64/ARM/Wasm 等原生指令提升回 CIL 并反编译为 C#，支持 Windows/Linux/Android/iOS/macOS/WebGL/PS4/Switch 等目标格式。提供 GUI、CLI 与内置 stdio MCP server（暴露 14 个工具）供 AI agent 调用；纯 C# 实现、无原生依赖，源码构建需 .NET 11 SDK。作者声明输出可能存在边界情况需人工检查。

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

- 6 个纯 C# lifter（x86/x64/ARMv7/ARM64/Wasm32/asm.js），无原生依赖
- 直接打开 apk/xapk/ipa/nsp/pkg/wasm 等存档格式
- 内置 MCP server，14 个工具供 AI agent 检索类型与反编译方法
- 元数据版本支持 v16–v112（Unity 5.3–7000.0）

## 适用场景

- 查看 IL2CPP 游戏的类、字段偏移、方法 RVA 与交叉引用以制作模组
- 恢复自己丢失源码的已编译 Unity 项目
- 跨 PC/移动/WebGL/主机目标分析构建行为
- 让 AI coding agent 通过 MCP 检索元数据并反编译方法

## 场景标签

 · 领域:开发工具/逆向工程

## 证据(README 行号)

> L3: **Il2CppStudio** is a fast, 100% MIT-licensed, pure-C# decompiler and binary analysis suite built specifically for *
> L17: - **AI-Assisted Reverse Engineering:** Run Il2CppStudio headlessly via CLI or its built-in **MCP server** so AI cod
> L80: `Il2CppStudio.Cli` includes a built-in stdio MCP server (JSON-RPC 2.0 over `stdin`/`stdout`, with diagnostics stric

## 星数曲线

```mermaid
xychart-beta
    title "ningengit/il2cppStudio 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 48
    line [3, 8, 16, 21, 24, 25, 26, 28, 30, 31, 33, 34, 35, 37, 38, 39, 42, 44, 44]
```

2026-11-30 3 → 2026-12-27 44（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `abe0d51c50c9` · [字段定义](../../DATASET.md)*
