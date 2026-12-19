# HKUST-SAIL/tinyexp

⭐ 32 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HKUST-SAIL/tinyexp) · [官网](https://hkust-sail.github.io/tinyexp/) · 组织维护 · 中文 README

**用 PyTorch 对照实验学习深度学习的教学库**

TinyExp 以单文件实验的形式组织深度学习教学：每个实验一个 Python 入口文件，包含命令、设置与训练循环，通过'改变一个变量看结果'的对照方式演示模型行为。实验覆盖 TinyVLM 图像依赖验证、Gaussian Splatting 三维重建、MNIST 学习率、CLIP 检索、DDPM/Flow Matching 图像生成、DQN 经验回放、KWS/ASR/TTS 等，全部可在 CPU 离线运行，并提供多 GPU（Ray/torchrun）训练路径与中英文教程、Colab 入口、浏览器版 TinyVLM。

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

- 每个实验单文件入口，含命令、设置与训练循环
- 六个一分钟 CPU 对照实验，全部离线运行
- 支持 Ray 与 torchrun 两种多 GPU 启动方式
- 中英文教程与 Colab 入口

## 适用场景

- 我想在 CPU 上做对照实验理解模型各组件的作用
- 教学中让学生通过改变单个设置观察训练结果差异
- 从单文件示例逐步过渡到多 GPU 训练练习

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Train a model, change one thing, and see what it learned.
> L4:  Each experiment has one Python entry file with commands, settings and a training loop. Some share model or data cod
> L76: ## Choose a learning path


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4c0c5e17436c` · [字段定义](../../DATASET.md)*
