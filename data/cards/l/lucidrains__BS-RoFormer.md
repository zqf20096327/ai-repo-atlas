# lucidrains/BS-RoFormer

⭐ 1,083 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lucidrains/BS-RoFormer) · 个人维护

**音乐源分离模型 BS-RoFormer 的 PyTorch 实现**

ByteDance AI Labs 提出的 Band Split RoFormer 音乐源分离网络的 PyTorch 实现：模型沿频率（多频带）与时间做轴向注意力，并使用旋转位置编码。支持立体声训练与多音轨输出；同时提供后续论文提出的 Mel-Band 变体及用 flow matching 替代掩码预测的 FlowBSRoformer。通过 pip 安装，README 给出三个变体的模型构建代码示例；模型权重需参考社区开源训练仓库，README 本身不含预训练权重与训练流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BS-RoFormer 音频源分离网络实现（频率+时间轴向注意力）
- 支持立体声训练与多音轨输出
- 提供 MelBandRoformer 与 FlowBSRoformer 变体
- 模型构建代码示例，pip 安装

## 适用场景

- 把音乐拆分成人声/伴奏等多音轨
- 基于该架构训练自己的音频分离模型
- 对比 BS/Mel-Band/Flow 三种变体做音频研究

## 场景标签

 · 领域:音频/音乐信息处理

## 证据(README 行号)

> L5: Implementation of Band Split Roformer, SOTA Attention network for music source separation out of ByteDance AI Labs. 
> L38: $ pip install BS-RoFormer
> L43: ```python

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/BS-RoFormer 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1037 --> 1087
    line [1041, 1042, 1045, 1047, 1049, 1051, 1053, 1059, 1060, 1061, 1062, 1063, 1070, 1072, 1073, 1074, 1075, 1077, 1079, 1081, 1083, 1083]
```

2026-12-02 1,041 → 2026-12-31 1,083（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-25 · 置信度 high · 依据 README sha `72daf0bdbb46` · [字段定义](../../DATASET.md)*
