# b4rtaz/distributed-llama

⭐ 3,174 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/b4rtaz/distributed-llama) · 个人维护

**把家用设备组成集群加速 LLM 推理的分布式运行时**

通过张量并行与以太网高速同步，将多台家用设备组成集群运行 LLM 推理，内存占用按节点分摊，节点数越多推理越快。架构分为 root 节点（加载模型与权重、同步状态、处理自身分片）与 worker 节点（仅处理自身分片，无需模型配置），节点数须为 2 的幂。支持 Linux/macOS/Windows，针对 ARM 与 x86_64 AVX2 CPU 优化，另支持 Metal/Vulkan GPU 与 RDMA（实验性）。提供推理基准、CLI 聊天、worker 与 API 服务器四个命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- root/worker 两类节点的张量并行架构，内存按节点分摊
- 针对 ARM 与 x86_64 AVX2 CPU 优化，支持 Metal/Vulkan GPU 与实验性 RDMA
- 单条命令下载并启动 Llama 3.x、Qwen、DeepSeek R1 蒸馏等模型
- 提供 dllama inference/chat/worker/api 四种运行方式

## 适用场景

- 把家里多台电脑/树莓Pi组网跑单机放不下的大模型
- 在没有 GPU 的 CPU 设备上集群推理 LLM
- 通过 API 服务器对外提供模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L63: The project is split up into two parts:
> L71: * `dllama inference` - run the inference with a simple benchmark,
> L74: * `dllama-api` - run the API server.

## 星数曲线

```mermaid
xychart-beta
    title "b4rtaz/distributed-llama 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3138 --> 3177
    line [3141, 3142, 3143, 3144, 3146, 3147, 3149, 3150, 3151, 3153, 3152, 3155, 3156, 3158, 3159, 3160, 3161, 3163, 3165, 3167, 3168, 3170, 3172, 3174, 3174]
```

2026-11-30 3,141 → 2026-12-29 3,174（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b37a0a983095` · [字段定义](../../DATASET.md)*
