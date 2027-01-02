# ningengit/il2cppStudio

⭐ 49 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ningengit/il2cppStudio) · 个人维护

**给 Unity IL2CPP 游戏逆向者的纯 C# 反编译与分析套件**

针对 IL2CPP 后端构建的 Unity 游戏：还原被剥离的托管 DLL，解析 global-metadata.dat，将原生指令（x86/x64/ARM/Wasm32/asm.js 六种 lifter）提升回 CIL 并反编译为可编译 C#。支持 Windows/Linux/macOS/Android 的 GUI 拖放与无头 CLI，直接打开 apk/ipa/pkg/nsp 等归档，覆盖 Unity 5.3–7000.0 元数据版本。内置 stdio MCP 服务器（20 个工具）供 AI 编码代理查询类型、检查元数据与反编译方法。作者自述仍处开发中，边缘场景输出可能不完善。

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

- 纯 C# 实现全部 6 种架构 lifter，无原生依赖
- 支持 Windows/Linux/Android/PS4/Switch/WebGL 等多平台目标格式
- 内置 MCP 服务器（20 个工具）供 AI 代理调用反编译与元数据查询
- NativeAOT 单程序集冷导出约 6.7 秒

## 适用场景

- 检查游戏类结构、字段偏移、方法 RVA 与交叉引用以制作 mod
- 找回自己丢失源码的 IL2CPP 编译项目
- 导出 IDA/Ghidra 注释脚本辅助逆向分析
- 让 AI 编码代理通过 MCP 直接检索和反编译方法

## 场景标签

 · 领域:逆向工程/开发工具

## 证据(README 行号)

> L17: - **AI-Assisted Reverse Engineering:** Run Il2CppStudio headlessly via CLI or its built-in **MCP server** so AI cod
> L79: ## MCP Server (AI / Agent Integration)
> L81: `Il2CppStudio.Cli` includes a built-in stdio MCP server (JSON-RPC 2.0 over `stdin`/`stdout`, with diagnostics stric

## 星数曲线

```mermaid
xychart-beta
    title "ningengit/il2cppStudio 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 49
    line [21, 24, 25, 26, 28, 30, 31, 33, 34, 35, 37, 38, 39, 42, 44, 46, 47, 47]
```

2026-12-04 21 → 2027-01-02 47（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6c96b84b4d29` · [字段定义](../../DATASET.md)*
