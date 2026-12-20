# Furox-Art/deterministic-media-enhancer

⭐ 6 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Furox-Art/deterministic-media-enhancer) · 个人维护

**面向 AI agent 的本地离线图像/视频增强技能，无训练模型**

以 AI agent skill 形式发布的图像与视频增强工具：Rust CLI 基于 FFmpeg CPU 滤镜实现，不含训练模型、云服务或遥测，入口为 scripts/agent.py 与 SKILL.md。提供 auto/clean/denoise/bm3d/temporal/multiframe/blind 等 16 个预设，支持 1x–8x 缩放，输出 PNG 与 FFV1/H.264/HEVC 编码的视频；附 PSNR/SSIM 基准测试脚本。限制：仅支持 Linux/WSL，需 Python 3.10+、Rust 1.85+、FFmpeg 与 Bash；Rust crate 不发布到 crates.io，不支持 cargo install。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个确定性增强预设（BM3D 去噪、盲去卷积、多帧融合、时域去噪、稳像等）
- 无训练模型、无云端、无遥测，全程 CPU 离线运行（可选 CUDA 加速）
- 附 PSNR/SSIM 质量评测脚本与 CLIC/EuroSAT 基准数据
- 以 PyPI 与 npm 包发布 agent skill，同时支持源码构建

## 适用场景

- 让本地 AI agent 调用技能对图片/视频做去噪、缩放与复原
- 在离线、无遥测要求的环境下批量增强媒体文件
- 用基准脚本复现并验证去噪/融合质量指标

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: An AI agent skill for local, offline image and video enhancement without trained models, cloud services, telemetry o
> L17: The Rust CLI uses FFmpeg CPU filters and has no third-party Rust crate dependencies. Supported scales: 1x, 2x, 4x, 
> L112: The published 1.0.0rc5 artifacts are launcher-only and broken: the PyPI wheel ships `dme_package/launcher.py` plus

## 星数曲线

```mermaid
xychart-beta
    title "Furox-Art/deterministic-media-enhancer 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-20 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f63ce9cfcff5` · [字段定义](../../DATASET.md)*
