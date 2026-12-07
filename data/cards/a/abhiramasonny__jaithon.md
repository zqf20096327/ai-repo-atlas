# abhiramasonny/jaithon

⭐ 45 · Jai · MIT · 推送 2026-12-04 · [GitHub](https://github.com/abhiramasonny/jaithon) · 个人维护

**带字节码 VM 与 JIT 的垃圾回收语言，含 Metal GPU 数值模块**

Jaithon 是一门动态执行、带垃圾回收的编程语言，采用字节码 VM，架构参考 Java，语法融合 Rust 与 Python 的元素。语言本体除核心原语外均用 Jaithon 自身编写，支持类型检查、类、trait、enum、match、闭包、defer、模块系统等，并提供 REPL 与 VS Code 扩展。附带 Metal GPU 模块（std.gpu）、@trace JIT 编译装饰器，以及 numpy/pandas/OpenCV 的 Metal GPU 移植和 PyTorch 风格训练库。构建需 C11 编译器与 make；macOS 上 Metal/Cocoa 框架启用 GUI 与 GPU 模块，其余功能可不依赖它们运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字节码 VM + JIT（@trace 装饰器 8 次调用后编译热点函数）
- Tensor 类型支持形状级编译期类型检查
- Metal GPU 模块 std.gpu，每个操作均有 CPU 回退路径
- 提供 REPL、VS Code 扩展与编号式编译错误诊断

## 适用场景

- 在 Apple Silicon 上用 Metal GPU 运行数值计算与张量运算
- 作为可扩展的语言项目学习解释器/编译器实现
- 用 PyTorch 风格库进行模型训练

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L9: Jaithon is a dynamically executed and garbage collected language with a
> L36: present. On macOS the Metal and Cocoa frameworks enable the GUI and GPU

## 星数曲线

```mermaid
xychart-beta
    title "abhiramasonny/jaithon 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-07"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-26 45 → 2026-12-07 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `66417680ed57` · [字段定义](../../DATASET.md)*
