# Vxtzq/CrowdGPT

⭐ 678 · HTML · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**志愿者闲置电脑协同训练语言模型的桌面客户端**

CrowdGPT 在志愿者出借的电脑上协同训练语言模型，本仓库为客户端，配套桌面应用、headless 与浏览器模式、安装器与 Docker 镜像；任务分发与结果合并由单独的 CrowdGPT-Server 完成。客户端向协调器领取任务，与硬件匹配的另一志愿者成对下载 Crowd-v1.6 权重（658M 参数、Qwen3 tokenizer、350M 参数 engram 表），用相同数据切片与种子训练后分块上传权重增量，由协调器合并发布。客户端不执行协调器下发的代码，更新需维护者密钥签名。支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 多后端。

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

- 成对志愿者同数据同种子训练并上传权重增量，由协调器合并
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 六类 PyTorch 后端
- 更新需维护者密钥签名并校验文件哈希，客户端不执行远端代码
- 提供桌面应用、headless、Web 面板与多 GPU 运行方式

## 适用场景

- 把自己的 GPU/CPU 空闲算力贡献给协同训练
- 在无显示器的机器上以 headless 模式常驻训练
- 用 Docker 镜像在多种 GPU 后端上运行客户端

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 182 --> 723
    line [227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678]
```

2026-11-21 227 → 2026-12-20 678（+451）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e4d8f25fb892` · [字段定义](../../DATASET.md)*
