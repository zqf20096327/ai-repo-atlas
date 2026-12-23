# atakann/dgx-spark-recipes

⭐ 37 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/atakann/dgx-spark-recipes) · 个人维护

**NVIDIA DGX Spark 单机/双机的实测运行配方集：LLM 服务、图像、视频、语音**

面向 NVIDIA DGX Spark（GB10，128 GB 统一内存）的配方集合，覆盖 LLM 服务、决策模型、图像生成、视频生成、语音合成与转写等任务，支持单机或两台 Spark 经 ssh + QSFP 链路协同运行。每个配方固定容器镜像、引擎版本与模型 revision，并附带实测数据（如 tok/s、每张图耗时、WER）。通过 run-recipe.sh 脚本运行，需 Docker with NVIDIA runtime，--setup 负责构建镜像与下载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个配方固定容器镜像、引擎版本与模型 revision
- 附带实测数据：吞吐、每图耗时、WER 等
- 支持两台 Spark 经 ssh/QSFP 的 TP=2 协同运行
- 覆盖 llm/decision/image/video/speech/audio 多任务

## 适用场景

- 在 DGX Spark 上按实测数据选择模型与引擎组合部署 LLM 服务
- 用两台 Spark 跑 TP=2 的大模型推理
- 在 GB10 上本地生成图像、视频或转写语音

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: Recipes for the NVIDIA DGX Spark (GB10, 128 GB unified memory), on one Spark or two: LLM serving, image,
> L6: video and speech, and vision (detection and tracking on video). Each one was run and measured on Sparks.
> L9: - pins the container image, the engine version and the model revision

## 星数曲线

```mermaid
xychart-beta
    title "atakann/dgx-spark-recipes 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 38
    line [25, 26, 28, 29, 30, 34, 37, 37]
```

2026-11-24 25 → 2026-12-23 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5214b58cd5d5` · [字段定义](../../DATASET.md)*
