# mindspore-ai/mindarmour

⭐ 92 · Python · Apache-2.0 · 推送 2026-10-26 · [GitHub](https://github.com/mindspore-ai/mindarmour) · 组织维护 · 中文 README

**为 MindSpore 用户提供模型安全与可信增强工具箱**

MindArmour 是 MindSpore 生态下的 AI 安全与隐私工具箱（v2.0），包含三个模块：对抗鲁棒性模块提供对抗样本生成、检测、模型防御与评估四类子功能；模糊测试模块以神经元覆盖率增益为指导生成测试样本；隐私保护与评估模块提供基于高斯机制的差分隐私优化器（SGD/Momentum/Adam，支持 RDP/ZCDP 预算监控）以及基于成员推断的隐私泄露风险评估。版本须与 MindSpore 版本对应，源码或 pip 安装。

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

- 对抗样本生成、检测、模型防御与评估四类子模块
- 以神经元覆盖率增益为指导的神经网络模糊测试
- 差分隐私优化器支持 SGD/Momentum/Adam 与自适应策略，提供 RDP/ZCDP 预算监控
- 基于成员推断方法的模型隐私泄露风险评估

## 适用场景

- 评估并增强模型抵御对抗攻击的鲁棒性
- 对神经网络模型进行安全模糊测试
- 训练中加入差分隐私以保护训练数据
- 评估模型是否存在成员推断导致的隐私泄露风险

## 场景标签

`网络安全` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L9: MindArmour focus on security and privacy of artificial intelligence. It is committed to enhancing the trustworthines
> L15: Adversarial robustness module is designed for evaluating the robustness of the model against adversarial examples, 
> L65: Due the dependency between MindArmour and MindSpore, please follow the table below and install the corresponding Mi

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/mindarmour 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-13 92 → 2026-12-12 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `69275abfafb6` · [字段定义](../../DATASET.md)*
