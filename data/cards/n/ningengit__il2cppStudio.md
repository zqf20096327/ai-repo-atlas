# ningengit/il2cppStudio

⭐ 37 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ningengit/il2cppStudio) · 个人维护

**面向逆向工程者的 Unity IL2CPP 反编译与分析工具套件**

纯 C# 编写的 Unity IL2CPP 游戏反编译与二进制分析套件，目标是把游戏二进制或主机存档直接还原为可读、可编译的 C# 代码。内置 6 个反汇编 lifter（x86/x64/ARMv7/ARM64/Wasm32/asm.js），支持从 .apk/.ipa/PS4 .pkg/Switch .nsp/WebGL 构建直接加载，无需 Il2CppDumper 等外部工具；提供 GUI（Avalonia）与专用 CLI，CLI 面向 AI agent 与 CI 无头使用。项目自述仍在进行中，边缘用例输出可能不完善；Switch 加载需用户自备 prod.keys，工具本身不附带主机密钥。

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

- 纯 C# 核心，零原生依赖，编译一次多平台运行
- 支持 Windows/Linux/Android/WebGL/PS4/Switch 多目标直接加载
- 专用 CLI 支持无头导出完整 C# 工程，便于 AI agent 与 CI 脚本调用
- 元数据版本覆盖 v16–v108（Unity 5.3 至 6000.6）

## 适用场景

- 把 Unity IL2CPP 游戏二进制还原为可编译的 C# 工程
- 在 Android 设备上直接反编译已安装的 IL2CPP 游戏
- 通过 CLI 在自动化流水线中批量加载与导出游戏构建

## 场景标签

 · 领域:开发者工具/逆向工程

## 证据(README 行号)

> L3: Il2CppStudio is a high-performance, 100% MIT-licensed, pure-C# decompiler and binary analysis tool built specificall
> L14: - **First-Class CLI for AI Agents & Automation:** Alongside the GUI, Il2CppStudio ships with a dedicated CLI (`Il2C
> L13: - **Runs Natively Everywhere:** Built on .NET 11 and Avalonia UI, Il2CppStudio runs natively on **Windows (`x64`/`a

## 星数曲线

```mermaid
xychart-beta
    title "ningengit/il2cppStudio 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 38
    line [3, 8, 16, 21, 24, 25, 26, 28, 30, 31, 33, 34, 35, 35]
```

2026-11-30 3 → 2026-12-18 35（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e7a4a834b92e` · [字段定义](../../DATASET.md)*
