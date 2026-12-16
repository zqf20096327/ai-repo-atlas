# HyperGAN/HyperGAN

⭐ 1,181 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**面向开发者的 GAN 生成模型训练框架，带 CLI 与 Web 观测台**

基于 PyTorch 的生成对抗网络训练框架，从 TOML 声明式配方（hypergan-model/1）训练生成模型，内置 5 个打包配方（gaussian-grid、image-folder-128、colorization-128、CIFAR-10 等）。提供 Docker 风格的运行管理 CLI（train/ps/tag/gc/rm）、Python API（129 个类型化符号）、本地 Web Observatory 实时查看训练曲线，支持 NCCL 多 GPU 训练，并将 EMA 生成器导出为 bundle/pt2/onnx/safetensors 四种独立格式。多主机训练标注为实验性。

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

- TOML 声明式配方驱动，hypergan new 可从图片文件夹自动检测分辨率并配置模型
- Docker 风格运行注册表：Run ID、Slug、Tag，任意目录下管理训练
- 本地 Web Observatory 实时查看学习曲线与逐层架构表
- EMA 生成器导出为 .pt/pt2/onnx/safetensors 四种格式

## 适用场景

- 在自己的图片数据集上训练生成对抗网络模型
- 用命令行跟踪、对比和恢复多个训练运行
- 将训练好的生成器导出为 onnx/safetensors 用于部署

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: HyperGAN 2.5.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L28: |**5 Packaged Wheel Recipes**|`gaussian-grid`, `image-folder-128`, `colorization-128`, `cifar10-tiny-transformer`, 

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-12-09", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1180 --> 1184
    line [1183, 1181, 1182, 1181, 1181]
```

2026-11-17 1,183 → 2026-12-16 1,181（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `dbfa765ad2ca` · [字段定义](../../DATASET.md)*
