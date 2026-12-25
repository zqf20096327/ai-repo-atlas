# google/allocation-instrumenter

⭐ 491 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/google/allocation-instrumenter) · 组织维护

**Java 字节码改写 agent：为每次内存分配注入回调**

基于 java.lang.instrument API 与 ASM 的 Java agent，对程序中每处分配点做字节码改写，在分配发生时调用用户自定义回调。使用方实现 Sampler 接口并注册到 AllocationRecorder，也可通过 ConstructorInstrumenter 对特定类的构造函数植入回调。以 Maven Central 依赖形式分发，当前版本 3.3.4，由 Google 维护。README 未涉及 AI 相关内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 java.lang.instrument API 与 ASM 改写字节码
- Sampler 接口回调捕获每次对象分配（数量/类型/大小）
- ConstructorInstrumenter 支持对特定类构造函数植入回调
- 经 Maven Central 以依赖形式分发

## 适用场景

- 跟踪 Java 程序中的对象分配行为
- 对特定类的构造调用做插桩监控

## 场景标签

 · 领域:开发工具/JVM 诊断

## 证据(README 行号)

> L1: The Allocation Instrumenter is a Java agent written using the
> L2: [java.lang.instrument][] API and [ASM][]. Each allocation in your Java program

## 星数曲线

```mermaid
xychart-beta
    title "google/allocation-instrumenter 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 489 --> 492
    line [491, 490, 491, 491]
```

2026-11-26 491 → 2026-12-25 491（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `cc37fe359cef` · [字段定义](../../DATASET.md)*
