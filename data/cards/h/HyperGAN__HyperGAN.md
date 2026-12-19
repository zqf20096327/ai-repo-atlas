# HyperGAN/HyperGAN

⭐ 1,181 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**面向开发者的可组合 GAN 训练框架：TOML 配方训练、监控并导出生成模型**

以 PyPI 包发布的生成对抗网络训练框架（v2.8.0，Python 3.11–3.14，MIT）：通过声明式 hypergan-model/1 TOML 配方与 HNDL 神经图/ParticleGAN 机制训练生成模型，配套 Docker 风格 CLI（train/ps/tag/sample/gc 等子命令）、类型化 Python API（131 个公开符号）、本地 Web Observatory 实时训练面板，以及 hypergan build 导出 ONNX、WebGPU/WASM、游戏引擎套件等边缘部署产物。支持 NCCL 多 GPU 与运行注册表管理；多主机训练标注为实验性。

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

- 5 个打包配方与声明式 TOML 模型定义，hypergan train/validate/sample 全流程 CLI
- Run ID/Slug/Tag 的运行注册表与 Docker 风格 ps/gc/rm 生命周期管理
- 本地 Web Observatory 实时学习曲线与指标监控（127.0.0.1:8765）
- 导出 ONNX、WebGPU/WASM、Unity/Unreal/Godot 套件、safetensors 等部署产物

## 适用场景

- 用自己的图片文件夹训练一个生成模型并实时查看训练曲线
- 把训练好的生成器导出为 ONNX 或 WebGPU/WASM 应用部署到边缘设备
- 在单机多 GPU 上跑 CIFAR 配方并对比不同运行的超参实验

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: HyperGAN 2.8.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L8: **Train generative models. Follow their progress. Export the result.**

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-13", "2026-12-19"]
    y-axis "stars" 1180 --> 1183
    line [1181, 1182, 1181, 1181]
```

2026-11-20 1,181 → 2026-12-19 1,181（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c56b3c1ece54` · [字段定义](../../DATASET.md)*
