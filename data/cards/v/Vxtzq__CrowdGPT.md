# Vxtzq/CrowdGPT

⭐ 683 · HTML · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**志愿者闲置设备协同训练语言模型的客户端**

CrowdGPT 的客户端仓库：提供桌面应用、headless 与浏览器模式、安装器及 Docker 镜像。用户出借算力后，客户端向协调器（CrowdGPT-Server）领取任务，与硬件匹配的另一志愿者成组，双方从 Hugging Face 下载 Crowd-v1.6 当前权重（658M 参数解码器、Qwen3 分词器、350M engram 表），在同一数据切片上以相同种子与步数训练，分块上传权重增量，由协调器合并发布新权重。客户端只接收权重与数据、不执行协调器下发的代码，更新需维护者密钥签名与哈希校验。支持多 GPU 品牌后端，无 GPU 可用 CPU（较慢）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 志愿者设备成组协同训练，上传权重增量由协调器合并
- 支持 NVIDIA CUDA/AMD ROCm、DirectML/Intel Arc XPU/Apple Silicon MPS/CPU 后端
- 客户端不执行协调器代码，更新经密钥签名与哈希校验
- 提供桌面应用、headless、Docker 与源码多种运行方式

## 适用场景

- 用闲置电脑或 GPU 参与分布式语言模型训练
- 在无显示器的机器上以 headless 模式后台训练
- 无需数据中心即可加入协作训练网络

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 183 --> 728
    line [228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683]
```

2026-11-22 228 → 2026-12-21 683（+455）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c471942cbbcd` · [字段定义](../../DATASET.md)*
