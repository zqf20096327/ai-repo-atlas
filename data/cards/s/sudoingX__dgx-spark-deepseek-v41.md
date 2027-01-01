# sudoingX/dgx-spark-deepseek-v41

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/sudoingX/dgx-spark-deepseek-v41) · [官网](https://huggingface.co/sudoingx/DeepSeek-V4.1-Flash-1214-EXL3-2.6bpw-1xSpark) · 个人维护

**在 DGX Spark 上以量化权重与修补版 vLLM 运行 DeepSeek-V4.1-Flash 的部署方案**

将 DeepSeek-V4.1-Flash 官方检查点重编码为 EXL3 量化权重，在单台或两台 NVIDIA DGX Spark（GB10）上由打了补丁并附带自研解码内核插件的 vLLM 提供服务。关键机制包括：路由专家按敏感度逐个选位宽（平均 2.80 bpw）、Engram 表格从 NVMe 读取、双机走 ConnectX 链路的张量并行、单机版将专家流式存放于 SSD 并以固定内存池加 O_DIRECT 预读。提供 Docker 引擎镜像、安装脚本与启动脚本，权重发布在 Hugging Face 仓库。限制：需要 1-2 台 DGX Spark，1M 上下文窗口尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15,360 个路由专家逐个按测量敏感度选择 2-5 bit EXL3 位宽编码
- 单机 SSD 专家流式读取（80 GiB 常用专家固定内存池，O_DIRECT 换入）
- 双机 ConnectX 链路张量并行，单请求 262,144 token 上下文并支持视觉输入
- 提供 v2.2/v2.1/v2.0 等多版本权重构建与带原始数据的基准记录

## 适用场景

- 在没有数据中心 GPU 的 DGX Spark 上本地部署 DeepSeek-V4.1-Flash
- 用两台 Spark 组建张量并行推理服务
- 以 256K 级长上下文带图片做代码/问答推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: DeepSeek-V4.1-Flash on 1x or 2x NVIDIA DGX Spark, from weights we quantized out of the official checkpoints, served 
> L21: - **Engine** `dsv41-serve:v7` = v6 + the plugin's expert pool (`csrc/expert_disk.cpp`, `expert_disk.py`, `onebox.py
> L24: - **To run it:** One DGX Spark in the quickstart. On two Sparks nothing changes except the image: `git pull` and `.

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/dgx-spark-deepseek-v41 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-31 60 → 2027-01-01 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `94aa248378ed` · [字段定义](../../DATASET.md)*
