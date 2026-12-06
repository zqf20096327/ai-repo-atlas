# Vxtzq/CrowdGPT

⭐ 559 · HTML · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练 LLM 的开源框架**

CrowdGPT 将 LLM 训练任务分发到志愿参与的机器上：客户端向服务器领取任务，按 3 人池分组，从 Hugging Face 下载当前权重并在各自数据分片上训练，上传权重差值，服务器剔除离群值后合并为全局模型。当前模型 Crowd-v1 为 658M 参数解码器（Qwen3 tokenizer、engram 查找表）。支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 后端，安装器自动检测硬件匹配 PyTorch 构建；客户端不执行服务器下发的代码。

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

- 3 人池训练-上传差值-去离群-合并的分布式训练机制
- 支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 多后端
- 不装满 VRAM 的层保留在内存中流式读取
- 提供 --doctor 环境自检与 web 仪表盘

## 适用场景

- 贡献闲置 GPU/CPU 参与协作式 LLM 训练
- 在一台机器上用多 GPU 同时运行多个客户端进程
- 在服务器或 SSH 环境以 headless 模式后台训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L49: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L57: 1. The client asks the server for a task and is placed in a pool of 3 volunteers with compatible hardware.
> L62: The current model, Crowd-v1, is a 658M-parameter decoder (24 layers, 2048-token context, Qwen3 tokenizer) with an e

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 6 --> 609
    line [56, 181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559]
```

2026-11-06 56 → 2026-12-06 559（+503）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bd1327736af8` · [字段定义](../../DATASET.md)*
