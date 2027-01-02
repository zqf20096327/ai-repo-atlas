# sfxnz/spark-recipes

⭐ 10 · Python · 推送 2026-12-31 · [GitHub](https://github.com/sfxnz/spark-recipes) · [官网](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer) · 个人维护

**NVIDIA DGX Spark 本地 LLM 一键部署配方集**

面向 1x/2x NVIDIA DGX Spark (GB10) 的本地大模型服务配方集合，共 14 条，每条固定容器镜像 digest 与权重版本。通过 git clone 对应仓库并执行 run.sh 完成镜像构建、权重拉取与服务启动（含 TP=2 双节点 vLLM 与 API 网关），stop.sh 排空请求。每条配方附实测性能数据（decode/prefill/冷启动/KV 缓存），原始证据存于各仓库的 evidence/ 或 results/ 目录；双节点通过 QSFP RoCE 直连。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 条配方，每条固定容器镜像 digest 与权重 revision
- run.sh 一条命令构建镜像、拉取权重并启动 vLLM 服务
- 附验证过的 decode/prefill/冷启动实测数据与证据目录
- 覆盖 EXL3 量化、TensorFold、FP8/NVFP4 等多种引擎与量化方案

## 适用场景

- 在 DGX Spark 单机或双机上按配方快速起本地 LLM 服务
- 按内存适配与实测数据选择合适的模型与量化方案
- 复现带证据链的性能基准

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: Spark Recipes by @sfxnz. One-command recipes for NVIDIA DGX Spark.
> L5: Choose a model for one or two NVIDIA DGX Sparks. Each recipe pins its container and weights. Use `./run.sh` to serve
> L26: ./run.sh   # builds image, fetches weights on both nodes, starts TP=2 vLLM + API gateway

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/spark-recipes 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `30dda34b5ee4` · [字段定义](../../DATASET.md)*
