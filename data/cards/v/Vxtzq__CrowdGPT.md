# Vxtzq/CrowdGPT

⭐ 566 · HTML · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练 LLM 的开源框架**

CrowdGPT 将大模型训练任务分发到参与者的机器上，替代单一数据中心的训练方式：客户端从协调服务器领取任务，进入 3 台硬件兼容设备的池子，从 Hugging Face 下载当前权重并在本地数据分片上训练，上传权重增量；服务器对比池内 3 份增量、剔除离群值后合并进全局模型并发布下一轮。当前模型 Crowd-v1 为 658M 参数 decoder。客户端不从服务器执行代码，仅接收权重与数据；支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 后端，提供桌面窗口、headless、Web dashboard 三种运行形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练任务按池分发：3 台硬件兼容设备同分片同种子训练，服务器合并权重增量并剔除离群值
- 客户端不执行服务器代码，仅接收权重与数据；更新通过本仓库签名的客户端发布
- 支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 后端，装满不下的层驻留 RAM 流式加载
- 提供 --doctor 只读环境自检与逐 GPU 多进程运行支持

## 适用场景

- 把自己闲置的 GPU/CPU 贡献给协作式 LLM 训练
- 在无数据中心、无 API key 的条件下参与大模型训练
- 在服务器/SSH 上以 headless 或容器方式持续训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L53: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L61: 1. The client asks the server for a task and is placed in a pool of 3 volunteers with compatible hardware.
> L63: 3. It uploads the weight delta. The server compares the 3 deltas of each pool, drops outliers, and merges the rest 

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 143 --> 604
    line [181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 566]
```

2026-11-08 181 → 2026-12-08 566（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `78ef492b2afc` · [字段定义](../../DATASET.md)*
