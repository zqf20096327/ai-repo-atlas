# lpalbou/mlx-gen

⭐ 56 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/lpalbou/mlx-gen) · [官网](http://www.lpalbou.info/mlx-gen/) · 个人维护

**Apple Silicon 本地图像/视频生成运行时**

基于 MLX 的本地生成运行时，提供 `mlxgen` 命令：文生图、图生图、指令编辑、掩码编辑、文生视频/图生视频/视频编辑、SeedVR2 与 SwiftVR 修复放大。用户先通过 download/prepare 显式下载模型，生成仅使用本地文件，适合桌面应用与长时间本地任务；提供量化模型包发布、LoRA 路由校验、能力检查 JSON 与进度回调。需 Python 3.10+ 与 macOS MLX 环境，仅面向 Apple Silicon 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Qwen Image、FLUX.2/FLUX.3、Wan2.2、MiniMax-H3、Bernini-R 等多种模型的生成与编辑路由
- 发布 MLX 优化的量化模型包（8-bit/4-bit/BF16），保留精度敏感层不量化
- SeedVR2 与 SwiftVR 两类图像/视频修复放大，`--stream-blocks --low-ram` 降低峰值内存
- 提供 `mlxgen capabilities` 能力检查、LoRA 兼容性预检与应用进度回调

## 适用场景

- 在 Mac 上本地生成/编辑图像与视频，不依赖云服务
- 桌面应用或工作流引擎通过 CLI/回调嵌入生成能力
- 下载官方模型的 MLX 量化包在有限内存内运行
- 对生成图像与视频做超分修复

## 场景标签

`图像生成` `视频生成` `模型量化` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: MLX-Gen is a local image and video generation runtime for Apple Silicon and MLX. It exposes
> L35: MLX-Gen runs supported Hugging Face source models after you download them locally. It also runs
> L141: MLX-Gen needs Python 3.10 or newer. On macOS it installs MLX 0.32.4 or later

## 星数曲线

```mermaid
xychart-beta
    title "lpalbou/mlx-gen 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 45 --> 57
    line [46, 47, 48, 49, 50, 51, 52, 53, 54, 56]
```

2026-11-19 46 → 2026-12-18 56（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8845e5be7c09` · [字段定义](../../DATASET.md)*
