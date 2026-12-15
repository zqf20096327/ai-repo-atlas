# gralliry/Adversarial-Attack-Generation-Techniques

⭐ 10 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/gralliry/Adversarial-Attack-Generation-Techniques) · 个人维护

**面向 CIFAR-10 的 9 种对抗攻击生成算法 PyTorch 实现**

基于 PyTorch 的对抗攻击生成技术研究/复现项目，实现 L-BFGS、FGSM、I-FGSM、MI-FGSM、DeepFool、C&W、JSMA、ONE-PIXEL、UPSET 九种攻击方法。提供攻击输入规范说明、识别模型训练脚本、攻击效果可视化与攻击后模型准确率测试；UPSET 需单独训练扰动生成模型。附各方法在有/无目标、可见/不可见扰动设定下的攻击后准确率结果表。以源码形式提供，需 Python 3.10 与 CUDA 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 9 种对抗攻击算法（L-BFGS/FGSM/I-FGSM/MI-FGSM/DeepFool/C&W/JSMA/ONE-PIXEL/UPSET）
- 提供攻击后模型准确率测试脚本与可视化脚本
- 附各方法在四种设定下的攻击后准确率结果表
- 包含识别模型训练流程与 UPSET 扰动生成模型的单独训练入口

## 适用场景

- 研究不同对抗攻击方法对 CIFAR-10 分类模型的攻击效果
- 为模型鲁棒性评估生成对抗样本
- 复现并对比经典对抗攻击算法的结果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Adversarial attack generation techniques for CIFAR-10 based on Pytorch: L-BFGS, FGSM, I-FGSM, MI-FGSM, DeepFool, C&W
> L46: Set the classifier to evaluation mode before attacking. Images should be tensors of

## 星数曲线

```mermaid
xychart-beta
    title "gralliry/Adversarial-Attack-Generation-Techniques 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `51f365b6e4a6` · [字段定义](../../DATASET.md)*
