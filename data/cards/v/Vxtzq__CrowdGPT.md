# Vxtzq/CrowdGPT

⭐ 554 · HTML · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练 LLM 的开源框架**

CrowdGPT 将 LLM 训练任务分发给志愿参与的机器而非单一数据中心：客户端向服务器领取任务并被分入 3 人硬件兼容池，从 Hugging Face 下载当前权重、在自己分片上训练后上传权重增量，服务器去除外点后合并进全局模型并发布。当前模型 Crowd-v1 为 658M 参数解码器（Qwen3 tokenizer）。支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 后端，提供安装脚本、Docker、桌面窗口/Web UI/headless 运行模式，客户端更新需维护者签名，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 人一池的分布式训练：同分片、同种子，服务器比对增量并去外点后合并
- 安装器自动检测硬件并匹配 PyTorch 构建，VRAM 不足的层保留在 RAM 中
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多后端与单机多 GPU 进程
- 客户端不执行服务器代码，更新需签名 manifest 验证

## 适用场景

- 贡献闲置 GPU/CPU 参与协作式 LLM 训练
- 无数据中心或预算条件下参与大模型训练项目
- 在服务器/SSH 环境以 headless 模式跑训练轮次

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L49: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L51: Instead of one datacenter doing all the work, CrowdGPT distributes training across participating machines.

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7 --> 603
    line [158, 56, 181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554]
```

2026-11-02 158 → 2026-12-05 554（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `628d328d3de0` · [字段定义](../../DATASET.md)*
