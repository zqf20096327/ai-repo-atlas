# google/allocation-instrumenter

⭐ 491 · Java · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/google/allocation-instrumenter) · 组织维护

**Java 开发者：字节码改写以插桩所有内存分配点的 Java agent**

基于 java.lang.instrument API 与 ASM 编写的 Java agent，通过改写字节码对程序中的每个分配点插桩，在每次分配时调用用户自定义回调。使用方式为实现 Sampler 接口并注册到 AllocationRecorder，也可通过 ConstructorCallback 与 ConstructorInstrumenter 对特定类的构造器插桩。发布于 Maven Central。README 未涉及 AI 相关内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 java.lang.instrument API 与 ASM 实现字节码改写
- Sampler 接口注册自定义分配回调
- ConstructorInstrumenter 支持对特定类构造器插桩
- 发布于 Maven Central

## 适用场景

- 编写自定义的 Java 内存分配跟踪代码
- 监控特定类构造器的调用情况

## 场景标签

 · 领域:开发工具/JVM 诊断

## 证据(README 行号)

> L1: The Allocation Instrumenter is a Java agent written using the
> L2: [java.lang.instrument][] API and [ASM][]. Each allocation in your Java program
> L11: In order to write your own allocation tracking code, you have to implement the

## 星数曲线

```mermaid
xychart-beta
    title "google/allocation-instrumenter 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-24", "2027-01-01"]
    y-axis "stars" 489 --> 492
    line [491, 490, 491, 491]
```

2026-12-02 491 → 2027-01-01 491（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6d71c27631bd` · [字段定义](../../DATASET.md)*
