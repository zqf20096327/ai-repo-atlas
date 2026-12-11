# HyperGAN/HyperGAN

⭐ 1,182 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**面向开发者的 GAN 训练框架：TOML 配方训练并导出生成器**

基于 PyTorch 的 GAN 训练框架，从 hypergan-model/1 TOML 声明式配方训练生成模型，提供 Docker 风格 CLI 与惰性加载的 Python API（129 个公开符号）。内置运行注册表（Run ID/Slug/Tag）、运行对比、多 GPU NCCL 队列、垃圾回收与 Web Observatory 实时观测界面。支持将 EMA 生成器导出为 bundle/pt2/onnx/safetensors 四种独立格式供部署。CPU 与 NVIDIA GPU（CUDA 13.0）两条安装路径均有说明，多主机训练标注为实验性。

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

- 5 个打包配方（gaussian-grid、image-folder-128、colorization-128、cifar10 等）随 wheel 分发
- Docker 风格 CLI 管理训练运行：ps/tag/compare/gc/rm 等子命令与全局注册表
- EMA 生成器导出为 bundle(.pt)/pt2/onnx/safetensors 四种独立格式
- 本地 Web Observatory 实时展示学习曲线、吞吐量与 GPU VRAM

## 适用场景

- 用 TOML 配方在本地训练图像 GAN 并在线查看训练曲线
- 将训练好的生成器导出为 ONNX 等格式部署到服务环境
- 在多 GPU 环境下排队与对比多组训练运行

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: **Train generative models. Follow their progress. Export the result.**
> L18: HyperGAN 2.4.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L201: ## Python Developer API (`import hypergan as hg`)

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1180 --> 1184
    line [1183, 1181, 1182, 1182]
```

2026-11-12 1,183 → 2026-12-11 1,182（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4ef23d97f3a1` · [字段定义](../../DATASET.md)*
