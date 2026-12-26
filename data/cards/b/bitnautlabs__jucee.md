# bitnautlabs/jucee

⭐ 58 · C · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bitnautlabs/jucee) · [官网](https://jucee.ai) · 组织维护

**在单台或多台 Apple Silicon Mac 上运行大型本地开源模型的应用**

Jucee 是一款免费开源的 macOS 应用，把大型开源模型（GLM-5.3 Flash、Qwen3.8 Flash Next、Muse Spark Open、DeepSeek V4.1 Flash、HY4-Flash，177–816B 参数）跑在用户自己的 Mac 上。单机内存不足时通过 SSD 流式读取，或将多台 Mac 组成集群以 Tensor/Pipeline/Co-Prefill 等模式分片运行，按各机内存与速度非对称分配负载；支持 Thunderbolt 5 RDMA、节点故障自动接管、投机解码与内置基准测试。面向想在本地运行超大模型的 Mac 用户与应用开发者，提供图形界面，无需命令行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Mac 集群运行单个模型，Asymmetric Tensor & Expert Parallelism 按各机内存与速度分片
- SSD streaming 使超过内存容量的模型（如 816B）可在 128 GB 单机上运行
- 节点或线缆故障自愈：剩余 Mac 自动接管，多级回退
- Co-Prefill 用第二台 Mac 加速长 prompt 读取，结果逐位一致

## 适用场景

- 在本地 Mac 集群上运行云端放不下/不想上传的超大开源模型
- 把本地模型作为后端接入自己的应用和 coding agent
- 用多台配置不同的 Mac 组建推理集群并保持容错

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: Jucee is a free, open-source Mac app that runs large AI models on your own
> L27: (Tencent). You download a model, click Launch, and chat with it, or connect
> L91: - **Four run modes.** Single, Pipeline, Tensor and Co-Prefill. Jucee picks the

## 星数曲线

```mermaid
xychart-beta
    title "bitnautlabs/jucee 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 63
    line [5, 7, 10, 11, 12, 13, 58]
```

2026-12-04 5 → 2026-12-26 58（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d4278ccd4542` · [字段定义](../../DATASET.md)*
