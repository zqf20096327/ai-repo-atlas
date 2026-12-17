# HyperGAN/HyperGAN

⭐ 1,181 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**GAN 生成模型训练框架：TOML 配方定义、CLI/API 训练与导出**

基于 PyTorch 的生成对抗网络训练框架（v2.6.0，MIT 许可），用声明式 TOML 配方（hypergan-model/1）定义模型，提供 Docker 风格 CLI 与懒加载类型化 Python API。内置 5 个打包配方（高斯网格、图像文件夹、CIFAR-10 等），支持运行注册表管理（Run ID/Slug/Tag）、多 GPU NCCL 训练、Web Observatory 实时监控，以及 hypergan build 导出 ONNX/safetensors/WebGPU/WASM/游戏引擎等边缘部署产物。安装需 Python 3.12+ 与指定版本 torch；多主机训练标注为实验性。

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

- 声明式 TOML 配方定义 GAN 模型，CLI 与 Python API 双入口
- Docker 风格运行管理：Run ID、Slug、tag、ps/status/gc 命令
- hypergan build 导出 ONNX、safetensors、WebGPU/WASM、Unity/Unreal/Godot 产物
- NCCL 多 GPU 训练与本地 Web Observatory 实时指标查看

## 适用场景

- 用自己的图像文件夹训练生成或着色模型
- 对比多次训练运行的 FID 指标并管理实验
- 将训练好的生成器导出为浏览器或游戏引擎可用的产物

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: HyperGAN 2.6.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a
> L28: |**5 Packaged Wheel Recipes**|`gaussian-grid`, `image-folder-128`, `colorization-128`, `cifar10-tiny-transformer`, 

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-09", "2026-12-13", "2026-12-17"]
    y-axis "stars" 1180 --> 1184
    line [1183, 1181, 1182, 1181, 1181]
```

2026-11-18 1,183 → 2026-12-17 1,181（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e6ffcd9d9ea7` · [字段定义](../../DATASET.md)*
