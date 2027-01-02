# AEON-7/AEON4-35B-A3B-LIBERATED

⭐ 6 · Shell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/AEON-7/AEON4-35B-A3B-LIBERATED) · [官网](https://huggingface.co/collections/AEON-7/qwen4) · 个人维护

**去除拒答的 Qwen4-35B-A3B 微调模型权重及 DGX Spark 部署配方**

该仓库发布基于 Qwen4-35B-A3B（MoE 架构，总参数 35B、每 token 约 3B 激活）修改部分权重得到的去拒答版本，提供 BF16、FP8、NVFP4 三种量化构建。仓库本体包含针对 NVIDIA DGX Spark（GB10、arm64）的 vLLM 镜像启动命令、AGENTS.md 自动化部署说明、停止脚本与实测内存/吞吐数据；权重托管在 Hugging Face，镜像仅支持 arm64，不支持 RTX/x86 与 Hopper GPU。部分 TP=2/TP=4 配置为推导值，尚未实测验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BF16/FP8/NVFP4 三种构建，自测拒答从 87/108 降至 0-2/108
- 提供 DGX Spark（GB10、sm_121）专用的 vLLM 镜像与逐条复制粘贴启动流程
- AGENTS.md 支持由 AI agent 检测硬件并按步骤启动服务
- 附实测显存占用表与吞吐对比数据（单流解码 2.49x 自测基准）

## 适用场景

- 在单台 DGX Spark 上本地部署 35B 级 MoE 大模型服务
- 需要无拒答行为的模型来完成特定研究或创作任务
- 用编码 agent 按 AGENTS.md 自动完成硬件检测与模型启动

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **AEON4 is Qwen4-35B-A3B with its refusals removed.** Qwen4-35B-A3B is the Qwen team's (Alibaba) open-weight mixture
> L22: Three builds: **BF16** (full precision, the reference), **FP8** (near-lossless, 70% of the size) and **NVFP4** (4-b
> L108:  Expect: GPU line contains `NVIDIA GB10`; next line `aarch64`; `mem_total_gib` about 119 and `mem_avail_gib` at le

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/AEON4-35B-A3B-LIBERATED 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-25 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `17c740fcb094` · [字段定义](../../DATASET.md)*
