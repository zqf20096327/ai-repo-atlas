# abhiramasonny/jaithon

⭐ 45 · Jai · MIT · 推送 2026-12-04 · [GitHub](https://github.com/abhiramasonny/jaithon) · 个人维护

**运行于字节码 VM 的通用编程语言，附 Metal GPU 数值/训练库**

Jaithon 是一门通用垃圾回收语言，含字节码 VM、arm64 JIT 与针对类型化代码的优化编译层，结构取自 Java、其余来自 Rust 和 Python。面向 Apple silicon 调优（Linux arm64 亦可构建），提供 std.gpu（编译到 Metal 的 GPU 内核）及一等机器学习库（jaitensor 训练库、jainum/jaiframe/jaicv 等 GPU 数值包）与机器人包（jaiROS、jaiZebo）。构建需 C11 编译器与 make；README 声明约 80% 原始代码由 Claude Code 等 agentic 工具协助产出，架构为人工设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字节码 VM + arm64 JIT + @compile 类型化编译层（SSA、NEON 向量化、磁盘缓存）
- @kernel GPU 内核编译到 Metal，CPU/GPU 同内核位一致结果
- jaitensor：Metal 常驻张量、autograd、Sequential、混合精度、SGD/Adam
- jaiROS 替代 ROS 2 Jazzy（22 个接口包、CDR 字节一致），jaiZebo 支持 PX4 SITL 锁步仿真

## 适用场景

- 在 Apple silicon 上写 GPU 内核与数值计算程序
- 用 jaitensor 训练 conv/attention 模型（MNIST/CIFAR 示例）
- 用 jaiROS/jaiZebo 构建与仿真机器人节点

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L9: Jaithon is a general-purpose, garbage collected language with a bytecode VM, an
> L17: machine learning (GPU tensors, autograd, numpy, pandas, scipy and OpenCV-style
> L214: `jaitensor` is GPU-first training in Jaithon: Metal-resident tensors,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `353c75d61329` · [字段定义](../../DATASET.md)*
