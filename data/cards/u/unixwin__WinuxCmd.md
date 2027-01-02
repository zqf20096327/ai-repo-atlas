# unixwin/WinuxCmd

⭐ 279 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/unixwin/WinuxCmd) · [官网](https://unixwin.dev/products/winuxcmd/) · 组织维护 · 中文 README

**给 Windows 开发者和 AI agent 原生运行 Unix 命令的单一可执行文件**

在 Windows 上原生运行的 GNU 风格 Unix 命令集合：单个多调用可执行文件提供 176 个 applet，覆盖 coreutils、findutils、grep/sed、util-linux、进程管理与 Cygwin/MSYS 桥接等家族，无需 WSL、Cygwin 或 MSYS2。2.0 版将命令核心迁移到 Rust 静态库并链入同一可执行文件，每条已接入命令经 GNU oracle 字节级对比、ctest 基线和新旧可执行文件矩阵三重门禁验证。提供 winget、安装包、便携 zip 与源码构建四种安装途径，另带 wpm 包管理器及配套 niubash shell。README 标题提及面向 developers and AI agents。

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

- 单个原生 Win32 可执行文件提供 176 个 Unix 命令，无运行时、无 VM
- Rust 命令核心经 GNU oracle 字节对比、ctest 基线、新旧矩阵三重门禁
- winget/安装包/便携 zip/源码四种安装方式，支持 x64 与 ARM64
- 附带 wpm 包管理器与 niubash shell 集成

## 适用场景

- 在 Windows 上直接运行 grep -rn、sed -i、find -exec 等命令
- 为在 Windows 上工作的 coding agent 提供原生 Unix 命令环境
- 脚本从 WSL/Cygwin 迁移到原生 Windows 路径而不做路径翻译

## 场景标签

 · 领域:开发者工具/命令行与终端

## 证据(README 行号)

> L1: WinuxCmd — Unix commands, native on Windows. 176 commands, one native executable, GNU-behavior differential gate.
> L26: **WinuxCmd skips the compromise.** One native Win32 executable that speaks
> L98: |**Build from source**|VS 2022 + CMake 3.30 + Ninja + Rust — see Building from source|

## 星数曲线

```mermaid
xychart-beta
    title "unixwin/WinuxCmd 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-27", "2027-01-02"]
    y-axis "stars" 276 --> 282
    line [277, 278, 279, 280, 281, 279, 279]
```

2026-12-04 277 → 2027-01-02 279（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0da01e274a0b` · [字段定义](../../DATASET.md)*
