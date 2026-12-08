# johnmarktaylor91/torchlens

⭐ 716 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/johnmarktaylor91/torchlens) · 个人维护

**给研究者的神经网络逐操作检查/可视化/干预工具库**

Python 库，围绕单一入口 tl.trace 记录前向传播中每个张量操作的结果与完整计算图，包含 800+ 元数据属性（形状、FLOPs、代码行号等）。提供激活/梯度选取与提取、计算图可视化（展开/折叠、按元数据着色）、基于 do-calculus 语法的消融与激活修补、多 trace 对比（Bundle）及 20+ 调试函数。无需 hook 或改动模型代码，支持动态控制流模型，在 6400+ 模型上做过验证。首次 trace 开销约为普通前向的数倍到数十倍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 tl.trace 调用记录全部操作级激活与完整计算图，无需 hook/包装器
- 选择器语法按函数、模块、因果影响选取激活或梯度
- do-calculus 风格干预：消融、导向、跨 run 激活修补，20+ 内置编辑
- 计算图可视化支持 rolled/unrolled、任意深度折叠与元数据映射

## 适用场景

- 提取任意模型的中间激活与梯度做机制可解释性分析
- 定位首个产生 NaN 的操作、排查死神经元与梯度爆炸
- 对激活做消融/修补并逐操作对比不同 run 的差异
- 为论文或教学生成模型计算图可视化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **Inspect, visualize and intervene on any operation in any neural network.**
> L34: Almost everything you do in TorchLens starts with one function, `tl.trace`. You don't have to set anything up. Pass
> L51: **Select** activations or gradients by any criteria, from simple ("every LayerNorm in the `transformer.h.5` module"

## 星数曲线

```mermaid
xychart-beta
    title "johnmarktaylor91/torchlens 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-08"]
    y-axis "stars" 665 --> 720
    line [669, 714, 713, 714, 715, 716, 716]
```

2026-11-08 669 → 2026-12-08 716（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74bf8e12a9a0` · [字段定义](../../DATASET.md)*
