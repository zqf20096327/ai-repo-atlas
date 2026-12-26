# OpenCML/Camel

⭐ 22 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OpenCML/Camel) · 组织维护 · 中文 README

**以 AI 为主要应用的图原生通用编程语言**

Camel 是一门图原生、多阶段、类型驱动的通用编程语言：程序即计算图，编译器直接读到意图与依赖，优化、求导、导出、执行都是图上的 pass，可用 Camel 自身编写并用 check 验证代数规则。支持节点 VM、字节码 VM、JIT、并行调度、GPU、ONNX 与 C++ 导出等多种后端，提供 Python 零拷贝互操作、语言服务器、格式化器与调试器。以 pip 包和源码构建分发，语言尚未到 1.0，拼写变更不保留兼容垫片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 程序即图：编译器直接获得意图与依赖，独立计算自动并行
- 优化/求导/导出是可组合、可用 check 验证的图变换函数
- grad(f) 在编译期将图重写为导数图
- 多后端：节点 VM、JIT、GPU、ONNX、独立 C++

## 适用场景

- 编写并部署训练与推理计算图，同一程序可在 VM/JIT/GPU 运行
- 将模型导出为 ONNX 或独立 C++ 程序
- 以 Python 调用 Camel 模块并零拷贝传递 NumPy 数组
- 自定义优化规则并以 check 验证其成立

## 场景标签

 · 领域:编程语言/编译基础设施

## 证据(README 行号)

> L5: **Camel** is a graph-native general-purpose programming language, with AI as its primary application.
> L34: These properties hold for every program where computation matters more than control flow. Training and deploying mo
> L58: |🚀 **Many back ends**|A node VM, a bytecode VM, a JIT, a parallel scheduler, GPU kernels, ONNX and standalone C++ —

## 星数曲线

```mermaid
xychart-beta
    title "OpenCML/Camel 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10dae1da99fc` · [字段定义](../../DATASET.md)*
