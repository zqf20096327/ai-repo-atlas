# atakann/dgx-spark-recipes

⭐ 39 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/atakann/dgx-spark-recipes) · 个人维护

**为 NVIDIA DGX Spark 用户提供经实测的 LLM/图像/视频/语音运行配方**

面向 NVIDIA DGX Spark（GB10，128 GB 统一内存）的配方集合，覆盖 LLM 服务、决策模型、图像生成、视频生成与语音（TTS/转写）五类任务，支持单机或两机（TP=2，经 ssh 与 QSFP/RoCE 链路协同）。每个配方以 YAML 固定容器镜像、引擎版本与模型 revision，附带实测吞吐或耗时数据，输出写入 ./out 且不改主机。通过统一的 run-recipe.sh 脚本运行，依赖 Docker（NVIDIA runtime）与 hf CLI。声明与 NVIDIA 及模型厂商无隶属关系，各模型许可各自保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个配方固定容器镜像、引擎版本与模型 revision，附带实测数据
- 支持单台或两台 Spark 协同（ssh + QSFP/RoCE，TP=2）
- 覆盖 LLM 服务、决策模型、图像、视频、语音五类任务
- 统一 run-recipe.sh 入口，--setup 构建镜像并下载模型

## 适用场景

- 在 DGX Spark 上以固定版本复现实测的 LLM 推理服务
- 比较不同引擎与量化方案在 GB10 上的吞吐
- 搭建本地图像/视频生成或语音转写流水线
- 用两台 Spark 跑大参数模型的张量并行

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: Recipes for the NVIDIA DGX Spark (GB10, 128 GB unified memory), on one Spark or two: LLM serving, image,
> L9: - pins the container image, the engine version and the model revision
> L36: A recipe is `recipes/<task>/<name>.yaml` and runs as `./run-recipe.sh <task>/<name>`.

## 星数曲线

```mermaid
xychart-beta
    title "atakann/dgx-spark-recipes 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 40
    line [26, 28, 29, 30, 34, 37, 38, 39, 39]
```

2026-12-03 26 → 2027-01-02 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `15ed2b26e73c` · [字段定义](../../DATASET.md)*
