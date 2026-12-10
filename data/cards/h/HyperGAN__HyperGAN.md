# HyperGAN/HyperGAN

⭐ 1,182 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/HyperGAN/HyperGAN) · [官网](https://hypergan.github.io/HyperGAN/) · 组织维护

**基于 TOML 配方训练生成式 GAN 模型的 Python 框架**

HyperGAN 以声明式 hypergan-model/1 TOML 配方定义生成模型，通过 CLI 或带类型的 Python API 训练 GAN，支持从图像文件夹自动推断分辨率与颜色模式并生成配置。训练过程可在本地 Web Observatory 实时查看学习曲线与指标，运行记录以全局注册表管理（Docker 风格的运行命名与控制命令）。支持多 GPU NCCL 训练，可导出 EMA 生成器为 .pt/pt2/onnx/safetensors 四种格式用于部署。CPU 可运行轻量命令与 toy 模板，图像训练需 GPU。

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

- 声明式 TOML 配方与 hypergan new 自动 scaffold/校验流程
- CLI 与 Python API 双入口，运行全局注册表管理（ps/tag/compare/gc）
- EMA 生成器导出为 bundle/.pt/.pt2/onnx/safetensors 四种格式
- 单主机多 GPU NCCL 训练与 Web 实时观测面板

## 适用场景

- 从自己的图像文件夹训练生成模型并导出部署
- 用 CLI 管理多次训练运行的对比、标记与恢复
- 在本地浏览器实时监控训练曲线与 GPU 占用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: **Train generative models. Follow their progress. Export the result.**
> L18: HyperGAN 2.3.0 trains generative models from declarative `hypergan-model/1` TOML recipes using HNDL neural graphs a

## 星数曲线

```mermaid
xychart-beta
    title "HyperGAN/HyperGAN 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-20", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1180 --> 1184
    line [1183, 1181, 1182, 1182]
```

2026-11-11 1,183 → 2026-12-10 1,182（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `326f3f78938d` · [字段定义](../../DATASET.md)*
