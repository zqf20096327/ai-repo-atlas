# HyperGAN/HyperGAN

⭐ 1,181 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**给训练与部署生成式模型的开发者提供可组合 GAN 框架**

基于 PyTorch 的 GAN 训练框架，从声明式 TOML 配方训练生成模型，提供 Docker 风格 CLI（train/ps/tag/gc/rm 等运行管理）与惰性加载的类型化 Python API（131 个公开符号）。支持多 GPU NCCL 训练、WebAssembly 实时训练观测面板、FID 评估，并可通过 hypergan build 导出 ONNX、safetensors、WebGPU/WASM 应用及游戏引擎套件等部署工件。内置 5 个打包配方，MIT 许可，PyPI 安装，支持 Python 3.11–3.14。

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

- 声明式 TOML 配方训练 GAN，内置 5 个打包配方与多个 starter 模板
- Docker 风格运行管理：Run ID/Slug/Tag、全局运行注册表、gc 垃圾回收与安全删除
- hypergan build 导出 ONNX/WebGPU-WASM/unity/unreal/godot/pt2 等部署工件
- 本地 Web Observatory 实时学习曲线与多 GPU NCCL 训练

## 适用场景

- 从图片文件夹训练自己的生成模型并导出部署工件
- 多 GPU 环境下做 GAN 训练实验并对比多次运行结果
- 通过浏览器实时观察训练曲线与采样预览
- 把生成器模型部署到边缘设备或游戏引擎

## 场景标签

`图像生成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L8: **Train generative models. Follow their progress. Export the result.**
> L18: HyperGAN 2.9.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L33: |**Verified Edge-Compute Builds**|Privacy-clean EMA generator builds (`hypergan build`) to canonical `hypergan-arti

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 1180 --> 1183
    line [1181, 1182, 1181, 1181]
```

2026-11-25 1,181 → 2026-12-24 1,181（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0b8adc2c762c` · [字段定义](../../DATASET.md)*
