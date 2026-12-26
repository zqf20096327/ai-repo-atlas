# HKUST-SAIL/tinyexp

⭐ 36 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HKUST-SAIL/tinyexp) · [官网](https://hkust-sail.github.io/tinyexp/) · 组织维护 · 中文 README

**单文件 CPU 深度学习实验集：一分钟理解算法原理**

以单文件 Python 脚本组织的 PyTorch 实验合集，覆盖 3D Gaussian splatting、TinyVLM、Tiny GPT、CLIP、U-Net、DQN、DDPM/Flow Matching 等主题，多数实验在 1–2 线程 CPU 上一分钟内完成训练与评估，实验同时输出可对照的结果对比（如关闭 replay、打乱图像、零学习率）以展示算法机制。提供 pypi 安装与 Colab playground，另含 torchrun 多 GPU 扩展路径。面向希望理解深度学习算法并测试自己想法的学习者与研究者。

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

- 24 个单文件实验，6 个核心实验在 CPU 上 8–35 秒完成
- 同一实验文件支持 CPU 起步与 torchrun 多 GPU 扩展
- 实验设计内置对照（shuffled/replay/zero-lr）以揭示算法行为
- 提供 Tiny GPT 与 TinyVLM 浏览器 playground，无需登录安装

## 适用场景

- 快速跑通一个深度学习实验来理解算法原理
- 在教学或自学中做受控对照实验
- 在无 GPU 的机器上验证自己的研究想法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  Single-file PyTorch experiments to understand deep learning algorithms and test your own ideas.
> L31: Open any experiment in the first column. One Python file holds the run commands, settings and training loop. Some e
> L79: ## Choose a learning path

## 星数曲线

```mermaid
xychart-beta
    title "HKUST-SAIL/tinyexp 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 37
    line [34, 32, 33, 34, 36, 36]
```

2026-12-19 34 → 2026-12-26 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0334398640c8` · [字段定义](../../DATASET.md)*
