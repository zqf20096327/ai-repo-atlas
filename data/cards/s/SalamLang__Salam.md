# SalamLang/Salam

⭐ 106 · TeX · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/SalamLang/Salam) · [官网](https://salamlang.github.io/Salam/) · 组织维护

**面向波斯语开发者的通用/系统级编程语言与编译器**

Salam 是一门静态类型的通用与系统编程语言，内置面向页面 UI 的 DSL（page: 块编译为 HTML/CSS/JS）。编译器支持五种后端：LLVM、C、原生机器码、JavaScript 与带垃圾回收的字节码解释器，且编译器与标准库均用 Salam 自身实现（自举）。支持英/波斯双语关键字，面向初学者与波斯语使用者，提供 Linux/macOS/Windows 安装脚本、官方 CDN 镜像、VS Code 等 11 个编辑器集成及 WebAssembly Playground。构建程序在 Linux/macOS 需系统 C 工具链（解释器模式除外）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种生成后端：LLVM/C/原生/JavaScript/字节码解释器
- 内置 page: DSL，一次构建可产出 web/android/ios/linux/macos/windows 目标
- 编译器、标准库与工具链全部用 Salam 自身编写（三阶段自举）
- 安装器自动尝试 cdn.salamlang.ir 镜像并回退 GitHub，附 sha256 校验

## 适用场景

- 波斯语母语者用母语关键字学习编程
- 用一套 page: 代码同时产出网页与桌面/移动应用
- 在受限网络环境下通过项目自带 CDN 镜像安装升级

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L5: Salam is a general-purpose and systems programming language designed for efficient software development, featuring a
> L175: Salam is statically typed and compiled. It has **five generators**, each one

## 星数曲线

```mermaid
xychart-beta
    title "SalamLang/Salam 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 60 --> 111
    line [68, 71, 80, 89, 90, 92, 93, 64, 102, 103, 102, 101, 102, 103, 104, 106, 107, 106, 106]
```

2026-10-27 68 → 2026-11-29 106（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `bef0ce48de58` · [字段定义](../../DATASET.md)*
