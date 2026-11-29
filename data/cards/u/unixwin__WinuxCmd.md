# unixwin/WinuxCmd

⭐ 277 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/unixwin/WinuxCmd) · [官网](https://unixwin.dev/products/winuxcmd/) · 组织维护 · 中文 README

**给 Windows 用户提供 176 个原生 Linux 命令的单文件工具**

一个 Windows 原生的多调用（multicall）可执行文件，在 Windows 路径上实现 GNU 语法的 176 个命令，覆盖 coreutils、findutils、grep/sed、util-linux 等，无需 WSL/Cygwin/MSYS2。2.0 版将 50 个命令的内核迁移到 Rust 静态库，保留 C++ 前端调度器；每个命令通过 GNU oracle 字节级对比、ctest 基线与新旧 exe 参数矩阵三重差异门验证。提供 winget、安装包、便携 zip 与源码构建四种获取方式，附带 wpm 包管理器和默认/Full 两个版本。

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

- 单文件 Win32 可执行文件提供 176 个 GNU 语法命令，无运行时与虚拟机
- 三重差异门验证：GNU oracle 字节等价、ctest 失败集、新旧 exe 对比矩阵
- 2.0 中 50 个命令运行 Rust 内核（winux-regex、流式 stdin、IO 注入）
- 自带 wpm 包管理器，可安装 jq、goawk、bsdtar 等工具

## 适用场景

- 在 Windows 上直接使用 grep/sed/find 等 Unix 命令处理文件
- 在 CI 或脚本中替代重量级的 WSL/Cygwin 方案
- 配合 niubash 获得 bash 语言环境的完整命令行体验

## 场景标签

 · 领域:开发者工具/命令行

## 证据(README 行号)

> L1: WinuxCmd — Unix commands, native on Windows. 176 commands, one native executable, GNU-behavior differential gate.
> L238: **Prerequisites:** Visual Studio 2022+ · CMake 3.30+ · Ninja · Rust (stable)

## 星数曲线

```mermaid
xychart-beta
    title "unixwin/WinuxCmd 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-29"]
    y-axis "stars" 268 --> 278
    line [274, 275, 276, 275, 269, 273, 272, 273, 274, 275, 277, 277]
```

2026-10-27 274 → 2026-11-29 277（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0437d93777c4` · [字段定义](../../DATASET.md)*
