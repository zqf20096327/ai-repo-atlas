# HKUST-SAIL/tinyexp

⭐ 32 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HKUST-SAIL/tinyexp) · [官网](https://hkust-sail.github.io/tinyexp/) · 组织维护 · 中文 README

**单文件 CPU 一分钟内跑通的 PyTorch 深度学习教学实验集**

每个实验封装为单个 Python 文件，包含运行命令、设置与训练循环，覆盖 3D 高斯溅射、CLIP、U-Net、DQN、TinyVLM、Tiny GPT、MNIST 分类、DDPM/Flow Matching、关键词-spotting、ASR/TTS、Wan 2.1 微调等主题。六个实验安装后离线在 CPU 上完成训练与评估，默认每个运行使用 1–2 CPU 线程。通过 launcher=mp/Ray/torchrun 支持多 GPU DDP 扩展。含浏览器端 TinyVLM 演示（131K 参数，无需登录），提供英文与中文文档。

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

- 六个离线实验在 CPU 上完成训练与评估（3D 溅射 10s、TinyVLM 25s、Tiny GPT 35s）
- 单 Python 文件封装运行命令、设置与训练循环
- 通过 Ray 或 torchrun 从 CPU 扩展到多 CUDA GPU
- 浏览器端 TinyVLM 演示，无需登录或安装

## 适用场景

- 在 CPU 上快速复现并修改深度学习算法实验
- 通过改变单一设置（如零学习率）观察模型行为变化
- 从单机 CPU 逐步过渡到多 GPU 分布式训练练习

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  Single-file PyTorch experiments to understand deep learning algorithms and test your own ideas.
> L33: All six train and evaluate offline after installation from `dev`. DQN needs the `rl` extra. Times cover one default

## 星数曲线

```mermaid
xychart-beta
    title "HKUST-SAIL/tinyexp 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 31 --> 35
    line [34, 32, 32]
```

2026-12-19 34 → 2026-12-21 32（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `54bb3733c6e0` · [字段定义](../../DATASET.md)*
