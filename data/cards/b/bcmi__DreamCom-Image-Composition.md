# bcmi/DreamCom-Image-Composition

⭐ 23 · Python · 推送 2026-11-10 · [GitHub](https://github.com/bcmi/DreamCom-Image-Composition) · 组织维护

**研究基线：微调文本引导修复模型实现主体插入合成**

论文 DreamCom 的官方仓库，提供图像合成（主体插入）的研究基线实现。方法为：给定某主体的 3~5 张参考图，基于 diffusers 库微调一个文本引导的修复模型，为该主体绑定特殊 token，再将微调后的模型应用到新背景图生成合成结果。仓库提供 environment.yml 环境配置、训练脚本 train.py 与测试脚本 test.py，并配套 MureCom 数据集的下载说明。README 另给出基于 libcom 的在线演示，以及图像合成论文/评测指标的汇总资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 diffusers 微调文本引导修复模型的主体插入基线
- 配套 MureCom 数据集用于训练与测试
- 提供 accelerate 启动的训练命令与批量 train_and_test.sh 脚本
- README 另维护图像合成论文与评测指标汇总资源

## 适用场景

- 复现 DreamCom 论文的图像合成实验结果
- 将指定主体对象插入任意背景图生成合成图像
- 作为 token-to-object 类合成方法的研究对照基线

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L19: Given a few (3~5) reference images for a subject, we aim to customize a generative model, which can insert this sub
> L21: Technically, we finetune a text-guided inpainting model based on the reference images of one subject, during which 

## 星数曲线

```mermaid
xychart-beta
    title "bcmi/DreamCom-Image-Composition 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d2991e33f79b` · [字段定义](../../DATASET.md)*
