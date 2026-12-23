# SalamLang/Salam

⭐ 115 · TeX · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/SalamLang/Salam) · [官网](https://en.salamlang.ir) · 组织维护

**支持波斯语/英语关键字、内置页面 DSL 的通用编译型编程语言**

Salam 是静态类型的通用与系统编程语言，内置将 page: 块编译为 HTML/CSS/JS 的领域专用语言，关键字支持英语与波斯语两套。编译器提供五个后端：LLVM、C、自研原生代码生成、JavaScript 输出和字节码 VM/树遍历解释器（解释器无需 C 工具链）。编译器、标准库与工具链均用 Salam 自身实现，通过种子二进制进行自举构建。提供 curl/powershell 安装脚本、 Iranian 网络下的官方 CDN 镜像（带 sha256 校验）、VS Code 等 11+ 编辑器扩展，以及 salam new/init 项目脚手架，支持 web/android/ios/linux/macos/windows 多平台目标。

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

- 五个编译后端（LLVM/C/native/JS/解释器），解释器无需 C 工具链
- 英语与波斯语双语关键字，编辑器词表由编译器表生成
- 内置 page: DSL 编译为 HTML/CSS/JS，--platform 覆盖 web 与移动/桌面端
- 官方 CDN 镜像服务受限网络下载，校验失败自动回退 GitHub

## 适用场景

- 波斯语母语者用母语关键字学习与编写程序
- 用一套 page: 代码构建 web、移动与桌面应用
- 受限网络环境下通过官方镜像下载安装编译器

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L5: Salam is a general-purpose and systems programming language designed for efficient software development, featuring a
> L172: Salam is statically typed and compiled. It has **five generators**, each one

## 星数曲线

```mermaid
xychart-beta
    title "SalamLang/Salam 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 105 --> 116
    line [106, 107, 106, 107, 108, 110, 111, 112, 113, 114, 115, 115]
```

2026-11-24 106 → 2026-12-23 115（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `a15bba18d29e` · [字段定义](../../DATASET.md)*
