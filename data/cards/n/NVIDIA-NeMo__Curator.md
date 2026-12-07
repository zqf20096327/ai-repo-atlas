# NVIDIA-NeMo/Curator

⭐ 1,885 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/NVIDIA-NeMo/Curator) · 组织维护

**给 ML 工程师与数据团队的 GPU 加速 LLM 训练数据清洗流水线工具包**

NeMo Curator 提供 GPU 加速、可重复的数据处理流水线，用于加载、过滤、去重、转换大规模文本、图像、视频与音频数据集。流水线由 Stage 组成、经可插拔 executor（默认 XennaExecutor）执行，可在单机 CPU 或多节点 Ray/Slurm 集群运行，基于 RAPIDS（cuDF/cuML/cuGraph）扩展。CPU 路径无需 GPU；CUDA 13 路径需 uv 覆盖文件安装且不支持标准 pip；音视频依赖 FFmpeg 需自建 Docker 镜像，26.09 起不再发布新的 NGC 容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖文本/图像/视频/音频四种模态的数据清洗与去重操作
- 基于 RAPIDS 与 Ray 的多节点、多 GPU 分布式执行
- 流水线由 Stage 组成，executor 按 Stage 自动扩缩副本
- 提供复现 Nemotron-CC 数据集的端到端 recipe 与 SDG 教程

## 适用场景

- 为 LLM 预训练/微调构建可重复的大规模数据清洗流水线
- 在 HPC Slurm 集群上做多节点文本去重与质量过滤
- 构建 ASR 转录、WER 过滤等语音数据集
- 用教程复现 Nemotron-CC 数据集与合成数据生成阶段

## 场景标签

`教程课程` `微调` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L10: **NeMo Curator helps ML engineers and data teams build repeatable, GPU-accelerated pipelines that load, filter, ded
> L124: NeMo Curator pipelines are composed of **stages**, each handling a discrete curation task (load, filter, dedupe, c
> L129: - **Executors** run the pipeline: the XennaExecutor (Cosmos-Xenna) is the production default, with experimental Ra

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/Curator 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1819 --> 1891
    line [1825, 1856, 1857, 1859, 1860, 1861, 1859, 1860, 1861, 1863, 1866, 1868, 1872, 1876, 1877, 1878, 1879, 1880, 1881, 1883, 1884, 1885, 1885]
```

2026-11-07 1,825 → 2026-12-07 1,885（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `23a7d745c594` · [字段定义](../../DATASET.md)*
