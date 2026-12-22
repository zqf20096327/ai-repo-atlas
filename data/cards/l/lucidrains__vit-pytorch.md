# lucidrains/vit-pytorch

⭐ 25,601 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lucidrains/vit-pytorch) · 个人维护

**研究者的 Vision Transformer 多变体 PyTorch 实现合集**

lucidrains 维护的 Vision Transformer 及其后续论文变体的 PyTorch 实现库，通过 pip 以 vit-pytorch 发布。除基础 ViT 外收录 SimpleViT、NaViT、DistillableViT、DeepViT、CaiT、CCT、CrossViT、MaxViT、MobileViT 等十余种结构变体，每个变体给出参数说明与最小化使用示例。定位为模型实现参考代码，不附带预训练权重（README 指向其他仓库获取），训练配置（如 patch_size 约束、dropout 参数）由使用者自行设置。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 4.8 天,年发版 24,28 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 安装:pypi 包 `vit-pytorch` 月下载 910,233

## 能力要点

- 提供基础 ViT 与 10+ 篇论文变体的 PyTorch 实现（SimpleViT/NaViT/CaiT/CCT 等）
- 支持从 Resnet 等教师网络蒸馏训练小型 ViT（DistillableViT）
- NaViT 支持多分辨率图像打包训练与嵌套张量路径
- pip install vit-pytorch 安装，逐变体给出最小使用示例

## 适用场景

- 在图像分类任务中搭建和训练 Vision Transformer
- 复现或实验 ViT 系列论文的架构变体
- 从卷积网络教师模型蒸馏得到小型视觉 Transformer

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Implementation of Vision Transformer, a simple way to achieve SOTA in vision classification with only a single trans
> L20: $ pip install vit-pytorch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/vit-pytorch 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 25588 --> 25607
    line [25589, 25593, 25595, 25596, 25598, 25600, 25601, 25602, 25599, 25593, 25595, 25592, 25595, 25597, 25601, 25604, 25606, 25605, 25604, 25600, 25601]
```

2026-11-23 25,589 → 2026-12-22 25,601（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4d512ce2b4e7` · [字段定义](../../DATASET.md)*
