# lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark

⭐ 36 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark) · [官网](https://lifeidle.github.io/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark/) · 个人维护 · 中文 README

**RTX 5090 24GB 本地 ComfyUI 模型实测基准与选型清单**

在单台 RTX 5090 Laptop（24GB）Windows 笔记本上以 ComfyUI v0.50.0 实测本地扩散模型的基准仓库：按画质、速度、无审查（研究用途）三张图表给出选型，计时数据来自机器自身 comfyui 日志，第三方数据单独标注未复测。收录 Qwen-Image、MiniMax H3、LTX-2.5、Wan、FLUX.2、Hunyuan3D 等模型的量化文件与实测耗时，附 40+ API 格式工作流 JSON、下载脚本、A/B 指标工具与环境/对比文档。限制：无审查合并模型继承基础模型许可，ComfyUI-Manager 内置列表为 0 条，需手动从 Hugging Face/Civitai 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三张选型图：画质最优、速度最优、无审查（研究）
- 实测数据取自本机 comfyui 日志，本地测量与第三方数据分开标注
- INT8 ConvRot 与 NVFP4 量化对比（NVFP4 需 CUDA 13）
- 仓库含 40+ API 格式工作流 JSON、532GB 模型清单与 A/B 方法论文档

## 适用场景

- 在 24GB 显卡上挑选本地图像/视频/音乐生成模型
- 查询特定模型在 5090 笔记本上的实测生成耗时
- 复用现成的 API 格式 ComfyUI 工作流跑基准测试

## 场景标签

`模型评测` `图像生成` `视频生成` · 领域:评测与运维

## 证据(README 行号)

> L1: # ComfyUI on RTX 5090 Laptop (24 GB) — Best Local Models, Measured
> L11: ## 🎯 Pick from three charts
> L68: |`data/`|Benchmark tables, coverage audits, download manifests, licence notes|

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/comfyui-5090-24gb-local-image-video-music-uncensored-benchmark 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-28 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8963a896f0c0` · [字段定义](../../DATASET.md)*
