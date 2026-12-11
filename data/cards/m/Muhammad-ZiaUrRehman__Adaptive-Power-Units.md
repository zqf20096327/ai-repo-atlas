# Muhammad-ZiaUrRehman/Adaptive-Power-Units

⭐ 24 · Jupyter Notebook · MIT · 推送 2026-11-08 · [GitHub](https://github.com/Muhammad-ZiaUrRehman/Adaptive-Power-Units) · 个人维护

**为图像分类研究者提供可学习激活函数 APU 的 PyTorch 实现**

实现 Adaptive Power Units（APU）：一种每层仅含 3 个可学习标量、指数有界于 (0.5,1.5) 的输入相关激活函数。仓库包含完整实现库 apu_lib、研究笔记本 APU_v2.ipynb、189 次训练运行的实验记录与分析脚本，对比 ReLU/GELU/PReLU/ACON-C 及两个对照变体，采用预声明协议、配对设计与 SHA-256 指纹保证可复现。面向深度学习研究者复现论文实验；完整运行约需 35 GPU 小时，检查点需另行从 Releases 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每层仅 3 个可学习标量的有界输入相关指数激活函数
- 189 次拟合、37,800 epoch 的完整实验记录随仓库存储
- 预声明实验协议、配对设计与逐运行 SHA-256 指纹
- torch.compile 下训练开销较 eager 降低，记录了逐方法计时与显存

## 适用场景

- 在 CIFAR-10/CIFAR-100 上复现论文的激活函数对比实验
- 将 APU 作为自定义激活函数接入自己的 PyTorch 模型
- 研究可学习激活函数的学习曲线与逐层指数画像

## 场景标签

 · 领域:深度学习/计算机视觉研究

## 证据(README 行号)

> L3: Adaptive Power Units (APUs) are activation functions that learn their own shape. Each input generates its own expone
> L11: This repository contains the full implementation, the complete experiment record and the analysis behind the paper.
> L44: |Training runs|189 fits, 37,800 epochs, about 35 GPU hours on an NVIDIA RTX 5070; no run diverged|

## 星数曲线

```mermaid
xychart-beta
    title "Muhammad-ZiaUrRehman/Adaptive-Power-Units 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 21 --> 25
    line [22, 24, 24]
```

2026-12-09 22 → 2026-12-11 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b1197f485370` · [字段定义](../../DATASET.md)*
