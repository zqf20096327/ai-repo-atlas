# jongyaoY/fignet

⭐ 25 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jongyaoY/fignet) · 个人维护

**科研用的 FIGNet 刚体动力学图神经网络仿真器 PyTorch 复现**

FIGNet 论文（Learning Rigid Dynamics with Face Interaction Graph Networks）的第三方 PyTorch 实现，附后续 FIGNet* 改进，用于复现论文中基于图神经网络的刚体动力学仿真。包含数据集生成（Mujoco 仿真 + robosuite 物体）、图预处理、训练与动画渲染脚本，提供预训练权重与预计算图下载。作者标注处于早期实验阶段，不保证产出与论文一致；仓库已被 graph-sim 取代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 实现 mesh/object 两类节点与四种边的图结构，含 face-face 消息传递
- 基于 Mujoco + robosuite 随机化生成 100k 轨迹数据集（共 1M 步）
- 提供 FIGNet 与 FIGNet* 多组预训练权重及预计算图下载
- 附带训练、预处理与 rollout 动画渲染脚本

## 适用场景

- 复现 FIGNet 论文的刚体动力学仿真结果
- 基于 GNN 学习物理仿真器并生成轨迹动画
- 在新物体/环境上测试学习到的仿真器的迁移表现

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L22: This repo is a **third party** implementation of the **FIGNet** [Learning Rigid Dynamics
> L54: The dataset contains 100k episodes of length 100 steps and 1M steps in total.
> L199: The FIGNet model was trained for `1M` steps with batch size `128`, and FIGNet*

## 星数曲线

```mermaid
xychart-beta
    title "jongyaoY/fignet 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-03 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f2acc01caf91` · [字段定义](../../DATASET.md)*
