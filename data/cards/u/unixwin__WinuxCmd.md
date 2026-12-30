# unixwin/WinuxCmd

⭐ 279 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/unixwin/WinuxCmd) · [官网](https://unixwin.dev/products/winuxcmd/) · 组织维护 · 中文 README

**在 Windows 原生运行 176 条 Unix 命令的单一可执行程序**

面向需要在 Windows 上使用 Unix 命令的用户：以单个原生 Win32 可执行文件提供 176 个命令小工具（覆盖 coreutils、findutils、grep/sed、util-linux 等），不依赖 WSL/Cygwin/MSYS2。2.0 版将命令核心迁至 Rust，通过 GNU oracle 字节级比对、ctest 基线与新旧行为矩阵三重差异门禁验证行为。提供 winget、安装包、便携包与源码构建四种获取方式；含独立 full 版命令集与内置 wpm 包管理器，另有配套 niubash shell 注入命令链接。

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

- 单一原生可执行文件，176 个命令小工具，无 VM/无运行时
- Rust 命令核心通过 GNU oracle 字节级差异门禁验证
- 提供 wpm 包管理器与 multicall 二进制（default/full 两个版本）
- 运行时消息支持按 WINUX_LANG 注入翻译目录

## 适用场景

- 在 Windows 上直接运行 grep -rn、sed -i、find -exec 等 GNU 语法命令
- 为 CI 脚本或批处理环境提供 Unix 命令行为
- 替代安装体积较大的 WSL 环境完成日常文件与文本处理

## 场景标签

 · 领域:开发者工具/命令行工具

## 证据(README 行号)

> L1: WinuxCmd — Unix commands, native on Windows. 176 commands, one native executable, GNU-behavior differential gate.
> L15: 💾 Install · 🚀 What's new in 2.0 · ⚡ Quickstart · 🔁 1.x → 2.0 · 📚 Docs · 中文

## 星数曲线

```mermaid
xychart-beta
    title "unixwin/WinuxCmd 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-27", "2026-12-30"]
    y-axis "stars" 276 --> 282
    line [277, 278, 279, 280, 281, 279, 279]
```

2026-12-01 277 → 2026-12-30 279（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `ab7498d01974` · [字段定义](../../DATASET.md)*
