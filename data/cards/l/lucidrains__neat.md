# lucidrains/neat

⭐ 42 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/lucidrains/neat) · 个人维护

**NEAT 神经进化算法的研究性实验代码库**

对 NEAT（增强拓扑进化神经网络）及其衍生研究的探索性代码实现（标注 wip）。提供安装脚本与训练脚本，支持将进化出的冠军 NEAT 网络蒸馏/行为克隆到 PyTorch MLP，并在 Gymnasium 环境中运行端到端的进化、行为克隆与验证流程（如 CartPole、LunarLander）。README 附大量引文覆盖 NEAT、自注意力混合 NEAT、模块化行为进化等研究方向，未给出 API 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将进化所得 NEAT 网络蒸馏/行为克隆为 PyTorch MLP
- 提供 Gymnasium 环境下的端到端进化训练与验证脚本
- 引用 11 项神经进化相关研究文献
- 以 install.sh 脚本与 uv 运行命令方式安装/使用

## 适用场景

- 在强化学习环境中实验神经进化算法训练
- 研究 NEAT 及其衍生算法的实现细节
- 将进化出的网络蒸馏到常规 PyTorch 模型

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Explorations into NEAT and some of its derivative research
> L15: Distill / behavior-clone an evolved champion NEAT network into any barebones PyTorch MLP:
> L30: To run the end-to-end CartPole evolution, behavior cloning, and validation:

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/neat 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-12 42 → 2026-12-11 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f5529d4ce70f` · [字段定义](../../DATASET.md)*
