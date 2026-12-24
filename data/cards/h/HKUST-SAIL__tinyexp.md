# HKUST-SAIL/tinyexp

⭐ 34 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/HKUST-SAIL/tinyexp) · [官网](https://hkust-sail.github.io/tinyexp/) · 组织维护 · 中文 README

**单文件 CPU 深度学习实验集：一分钟跑通并理解算法**

以单文件 PyTorch 脚本组织的深度学习教学实验库，覆盖 3D Gaussian splatting、Tiny GPT、TinyVLM、CLIP、U-Net、DQN、MNIST、DDPM/Flow Matching 等主题，每个实验将运行命令、配置与训练循环放在同一文件内。核心卖点是在 CPU 上以秒级到分钟级完成默认训练（如 Xeon 4314 单线程 10–35 秒），便于读者修改参数观察结果差异。官方文档按学习路径组织主题，另提供 Colab playground；多 GPU 通过 torchrun/DDP 运行同一文件。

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

- 6 个离线 CPU 实验，默认运行 8–35 秒
- 单文件内含运行命令、设置与训练循环
- 同一实验文件可经 torchrun 扩展到多 CUDA GPU
- 浏览器端 Tiny GPT / TinyVLM playground，无需登录安装

## 适用场景

- 逐文件阅读并修改训练循环以理解算法机制
- 在教学或自学中快速复现对照实验
- 在无 GPU 的机器上跑深度学习演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  Single-file PyTorch experiments to understand deep learning algorithms and test your own ideas.
> L40: |Tiny GPT|More context helped across a chapter, but lowered the probability of `e` after `Alic`.|35 s|

## 星数曲线

```mermaid
xychart-beta
    title "HKUST-SAIL/tinyexp 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 35
    line [34, 32, 33, 34, 34]
```

2026-12-19 34 → 2026-12-24 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d54899efeb31` · [字段定义](../../DATASET.md)*
