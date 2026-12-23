# HKUST-SAIL/tinyexp

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HKUST-SAIL/tinyexp) · [官网](https://hkust-sail.github.io/tinyexp/) · 组织维护 · 中文 README

**单文件 CPU 深度学习实验集，一分钟复现算法原理**

以单 Python 文件组织的 PyTorch 实验集合，覆盖 CLIP、3D 高斯泼溅、U-Net、DQN、TinyVLM、Tiny GPT、MNIST、DDPM/Flow Matching 等主题，每个文件包含运行命令、设置与训练循环；六个核心实验安装后在 CPU 上离线训练与评估，默认运行约 8–35 秒。附 TinyVLM 浏览器本地演示与按主题组织的学习路径；同一文件可经 torchrun/DDP 扩展到多 CUDA GPU。MIT 许可，捆绑的 MiniMind 代码为 Apache 2.0；DQN 实验需额外安装 tinyexp[rl]。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 CPU 实验安装后离线运行，单次默认运行 8–35 秒
- 单 Python 文件包含命令、设置与训练循环，可本地编辑
- 同一实验文件经 torchrun/DDP 扩展到多 GPU（需 CUDA 版 PyTorch）
- TinyVLM 模型可在浏览器本地运行，无需登录或安装

## 适用场景

- 通过动手改参数理解高斯泼溅、DDPM、CLIP 等算法行为
- 在无 GPU 的笔记本上快速跑通深度学习实验
- 按主题学习路径（视觉、语言、RL、图像生成）安排教学
- 在 CPU 验证想法后再迁移到多卡训练

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  Single-file PyTorch experiments to understand deep learning algorithms and test your own ideas.
> L9:  6 CPU experiments ·
> L31: Open any experiment in the first column. One Python file holds the run commands, settings and training loop. Some e

## 星数曲线

```mermaid
xychart-beta
    title "HKUST-SAIL/tinyexp 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 31 --> 35
    line [34, 32, 33, 34]
```

2026-12-19 34 → 2026-12-23 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1f23d62d676e` · [字段定义](../../DATASET.md)*
