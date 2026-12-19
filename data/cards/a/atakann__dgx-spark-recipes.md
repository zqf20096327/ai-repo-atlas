# atakann/dgx-spark-recipes

⭐ 30 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/atakann/dgx-spark-recipes) · 个人维护

**在单台或两台 DGX Spark 上运行并实测 LLM/图像/视频/语音的配方集**

面向 NVIDIA DGX Spark（GB10，128 GB 统一内存）的实测配方仓库，覆盖 LLM 服务、图像生成、视频生成、语音合成与转写、音频生成及视频目标检测跟踪，另含用于 agent 路由/分类的决策模型配方。每条配方锁定容器镜像、引擎版本与模型 revision，并附实测性能数据；通过统一的 run-recipe.sh 脚本运行，支持双机 TP=2（经 ssh 连接第二台 Spark）。声明与 NVIDIA 及模型厂商无隶属，各模型保留自身许可。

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

- 每条配方锁定容器镜像、引擎版本与模型 revision，附实测吞吐/耗时数据
- 统一 run-recipe.sh 入口，--setup 构建镜像并下载锁定版本模型
- 支持单机与双机 TP=2 配方，双机经 ssh/QSFP 链路协同
- 覆盖 llm/image/video/speech/audio/vision/decision 七类任务

## 适用场景

- 在 DGX Spark 上按实测数据选择模型与引擎组合部署本地 LLM 服务
- 复现图像、视频、语音等任务的推理流程并对照实测耗时
- 用两台 Spark 运行 TP=2 的大参数模型配方

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L1: dgx-spark-recipes: tested recipes for NVIDIA DGX Spark, one Spark or two
> L5: Recipes for the NVIDIA DGX Spark (GB10, 128 GB unified memory), on one Spark or two: LLM serving, image,
> L8: Every recipe:

## 星数曲线

```mermaid
xychart-beta
    title "atakann/dgx-spark-recipes 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 20 --> 31
    line [21, 22, 25, 26, 28, 29, 30, 30]
```

2026-11-20 21 → 2026-12-19 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `424eede7c49e` · [字段定义](../../DATASET.md)*
