# kernadium/kamerton

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kernadium/kamerton) · [官网](https://kamerton.kernadium.dev) · 组织维护

**同一神经网络配方在多引擎实现间的正确性与执行成本对比工具**

用同一残差 SwiGLU 网络训练配方在 C++、.NET、Julia、Mojo、Python、Rust 等多个独立引擎中实现，先以可读的 Python 参考定义预期计算，再通过 CLI 执行依赖检查、构建、测试与基准测量。每次计时前强制执行正确性检查，结果仅对特定源码、配置与机器有效。项目自称处于预览阶段，接口可能变更，完整基准矩阵尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一神经网络配方在 15 个引擎（6 个语言家族）中的独立实现
- doctor/setup/build/test 的显式分步 CLI 流程，构建与测试离线运行
- 基准测量前强制正确性检查，中断可续跑且拒绝混合不同源码的结果
- 基准点：forward batch 1、forward batch 16,384 与训练，覆盖 CPU/GPU

## 适用场景

- 比较同一网络配方在不同语言/引擎下的正确性与执行开销
- 教学场景中学习同一模型在不同技术栈的实现差异
- 在固定机器上复现并审计基准测量记录

## 场景标签

 · 领域:深度学习/基准测试与教育

## 证据(README 行号)

> L3: Kamerton implements the same neural-network recipe in several independent engines, so their
> L15: This is a preview. Results are preliminary, and interfaces may change.
> L100: |Family|Engines|

## 星数曲线

```mermaid
xychart-beta
    title "kernadium/kamerton 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e06cccbe35db` · [字段定义](../../DATASET.md)*
