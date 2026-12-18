# HyperGAN/HyperGAN

⭐ 1,181 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**基于 TOML 配方的 GAN 训练与部署框架，带 CLI 和 Python API**

HyperGAN 2.7.0 通过声明式 TOML 配方（hypergan-model/1）训练生成模型，内置 5 个打包配方（gaussian-grid、image-folder-128、colorization-128、CIFAR 相关等）。核心机制：Docker 风格的运行管理 CLI（ps/tag/gc/rm 等命令，带全局运行注册表与 Slug 命名）、lazy-loaded 类型化 Python API（131 个公开符号）、Foldlite DB WebAssembly 训练观测界面、多 GPU NCCL 分布式训练，以及 hypergan build 导出 ONNX/PyTorch/WebGPU-WASM/游戏引擎套件等便携边缘部署工件。MIT 许可，由 255labs 维护，需 Python 3.12+ 与 PyTorch 2.14.0（经测试版本）。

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

- 声明式 TOML 配方驱动训练，内置 5 个打包配方与多个入门模板
- Docker 风格 CLI 管理运行生命周期：ps/tag/gc/rm/runs compare
- hypergan build 导出 ONNX、PyTorch、WebGPU/WASM、Unity/Unreal/Godot 工件
- NCCL 多 GPU 训练与本地 Web 训练观测台（hypergan view）

## 适用场景

- 用打包配方或自有图像文件夹训练 GAN 生成模型
- 将训练好的生成器导出为边缘设备或游戏引擎可用的部署工件
- 多实验运行的可视化对比、标记与磁盘垃圾回收
- 通过 Python API 在现有流程中集成生成模型训练与采样

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: **Train generative models. Follow their progress. Export the result.**
> L18: HyperGAN 2.7.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L33: |**Verified Edge-Compute Builds**|Privacy-clean EMA generator builds (`hypergan build`) to canonical `hypergan-arti

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 1180 --> 1184
    line [1183, 1181, 1182, 1181, 1181]
```

2026-11-19 1,183 → 2026-12-18 1,181（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8e5663c6f04c` · [字段定义](../../DATASET.md)*
