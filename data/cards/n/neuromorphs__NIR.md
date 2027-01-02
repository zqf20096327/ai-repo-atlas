# neuromorphs/NIR

⭐ 202 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/neuromorphs/NIR) · [官网](https://neuroir.org/docs) · 组织维护

**给神经形态开发者提供跨框架/硬件迁移模型的中间表示**

NIR 是一套跨神经形态框架与技术栈共享的计算原语参考实现，作为平台间的模型交换格式：用户用 nir.write 保存源平台模型为 .nir 文件，再以 nir.read 在目标平台加载，实现模拟器与硬件平台间的模型迁移。README 声明目前有 9 个模拟器和 5 个硬件平台支持，包括 snnTorch、Norse、Nengo、Lava-DL 及 BrainScaleS-2、Xylo、Speck、SpiNNaker2 等。经 PyPI 发布，要求 Python 3.10+，另有论文可引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供计算原语集合与 .nir 格式的读写（nir.write/nir.read）
- 声明被 9 个模拟器和 5 个硬件平台支持
- 列出各框架对 NIR 的读写支持矩阵
- 附带 NIRData 神经形态数据交换中间表示

## 适用场景

- 把训练好的脉冲神经网络模型从模拟器迁移到硬件平台
- 在不同神经形态框架之间交换模型
- 为神经形态工具链提供统一的数据交换格式

## 场景标签

 · 领域:神经形态计算/模型互操作

## 证据(README 行号)

> L11: NIR is a set of computational primitives, shared across different neuromorphic frameworks and technology stacks.
> L12: **NIR is currently supported by 9 simulators and 5 hardware platforms**, allowing users to seamlessly move between 
> L39: NIR serves as a format between neuromorphic platforms and will be installed alongside your framework of choice.

## 星数曲线

```mermaid
xychart-beta
    title "neuromorphs/NIR 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 197 --> 203
    line [198, 199, 200, 202, 202]
```

2026-12-03 198 → 2027-01-02 202（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0872d681abb` · [字段定义](../../DATASET.md)*
