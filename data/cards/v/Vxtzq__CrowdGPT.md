# Vxtzq/CrowdGPT

⭐ 546 · HTML · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练大模型的框架**

CrowdGPT 将大模型训练任务分发给志愿参与的机器：客户端向协调服务器领取任务，被编入 3 人硬件兼容小组，从 Hugging Face 下载当前权重、在数据分片上训练并上传权重增量，服务器剔除离群增量后合并进全局模型 Crowd-v1（658M 参数，24 层，2048-token 上下文，Qwen3 tokenizer）。无需付费、API key 或集中 GPU 集群；客户端不执行服务器代码，更新需经维护者签名才安装。提供桌面窗口、Web dashboard、headless CLI 三种运行方式，支持匿名训练与账号体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 人一池的分布式训练：同分片同种子，服务器剔除离群增量后合并
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多后端，装不下 VRAM 的层驻留 RAM 流式加载
- 客户端更新需签名 manifest，不执行服务器下发的代码
- 五种训练范式、multi-token prediction、SparseLoCo 支持 50+ 客户端（opt-in）

## 适用场景

- 贡献闲置 GPU/CPU 算力参与众包训练大模型
- 在无数据中心预算的情况下参与 LLM 训练实验
- 以 --anon 匿名模式或账号模式运行 headless 客户端

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L49: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L62: The current model, Crowd-v1, is a 658M-parameter decoder (24 layers, 2048-token context, Qwen3 tokenizer) with an e

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 7 --> 595
    line [131, 158, 56, 181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546]
```

2026-11-01 131 → 2026-12-04 546（+415）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0191cdb8425f` · [字段定义](../../DATASET.md)*
