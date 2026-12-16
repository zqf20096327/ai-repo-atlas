# lucidrains/pi-zero-pytorch

⭐ 589 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/lucidrains/pi-zero-pytorch) · 个人维护

**给研究者复现 π₀ 机器人基础模型架构的 PyTorch 实现**

对 Physical Intelligence 提出的 π₀ 机器人基础模型架构的 PyTorch 实现。按作者说明，该架构可概括为简化版 Transfusion，采用 flow matching 生成策略、参数分离（mmDIT 的 Joint Attention），并构建在预训练视觉语言模型 PaliGemma 2B 之上。安装方式为 pip，使用示例展示模型实例化流程；提供 EFPO 包装类以接入自定义环境做在线学习。仓库以引用文献列表收尾，注明官方仓库已开源。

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

- π₀ 架构的 PyTorch 实现，基于 PaliGemma 2B 预训练视觉语言模型
- 采用 flow matching 进行策略生成，参数分离与 Joint Attention
- 提供 EFPO 类接入自定义环境做在线学习
- pip install pi-zero-pytorch 即可安装

## 适用场景

- 复现并研究 π₀ 机器人基础模型的架构
- 在自己的机器人环境中用 EFPO 做在线策略学习
- 在此基础上开展 flow matching / flow policy 相关实验

## 场景标签

 · 领域:机器人学习/深度学习研究

## 证据(README 行号)

> L5: Implementation of π₀ the robotic foundation model architecture proposed by Physical Intelligence
> L7: Summary of this work would be that it is a simplified Transfusion (Zhou et al.) with influence from Stable Diffusion
> L40: To do online learning, just wrap the model with the `EFPO` class

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/pi-zero-pytorch 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-12-10", "2026-12-16"]
    y-axis "stars" 587 --> 591
    line [590, 588, 589, 589]
```

2026-11-17 590 → 2026-12-16 589（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `620acb5bd7ff` · [字段定义](../../DATASET.md)*
