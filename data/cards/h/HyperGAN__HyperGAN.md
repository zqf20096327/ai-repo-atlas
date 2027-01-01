# HyperGAN/HyperGAN

⭐ 1,182 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**生成式模型训练框架：TOML 配方训练 GAN 并导出部署产物**

基于 PyTorch 的 GAN 训练框架（v2.10.1，Python 3.11–3.14，MIT 许可），通过声明式 `hypergan-model/1` TOML 配方使用 HNDL 神经图与 ParticleGAN 训练生成模型。提供 Docker 风格 CLI 与 Python API：run 注册、标签/比较/垃圾回收、采样与 FID 评估、WebAssembly Observatory 实时观测、远程 mirror 查看，并可将生成器导出为 ONNX、PyTorch、WebGPU/WASM、游戏引擎套件等边缘部署产物。内置 5 个打包配方（gaussian-grid、image-folder-128、colorization-128、CIFAR-10 等）。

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

- TOML 配方驱动的 GAN 训练，wheel 内置 5 个打包配方
- Docker 风格 CLI：Run ID/Slug/Tag 注册、ps/compare/gc 等运行管理
- 本地 Web Observatory 实时训练曲线与远程 mirror 查看
- 导出 ONNX/PyTorch/WebGPU/WASM/Unity/Unreal/Godot 等部署产物

## 适用场景

- 用自己的图片文件夹训练一个图像生成或上色模型
- 多组训练 run 的对比、评估与磁盘管理
- 把训练好的生成器导出为浏览器或游戏引擎可用的产物
- 多 GPU 环境下扩展 GAN 训练吞吐

## 场景标签

`图像生成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L8: **Train generative models. Follow their progress. Export the result.**
> L18: HyperGAN 2.10.1 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs 

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-13", "2026-12-30", "2027-01-01"]
    y-axis "stars" 1180 --> 1183
    line [1181, 1182, 1181, 1182, 1182]
```

2026-12-03 1,181 → 2027-01-01 1,182（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cac6d16b0d66` · [字段定义](../../DATASET.md)*
