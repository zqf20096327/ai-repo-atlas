# Vxtzq/CrowdGPT

⭐ 241 · HTML · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿设备分布式训练 LLM 的开源框架**

CrowdGPT 将大语言模型训练任务分发给志愿参与者的机器：客户端从服务器领取任务，3 人一组获得相同数据分片，从 Hugging Face 下载权重、本地训练后上传权重增量，服务器剔除离群增量并合并为全局模型。支持五种训练范式（backprop/solo/relora/dust/mosaic）、多 token 预测、稀疏/低位宽增量编码等带宽优化选项（均默认关闭）。提供图形窗口与 headless CLI 两种运行方式，含 --doctor 环境诊断与终端仪表盘。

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

- 志愿算力分布式训练：3 人一池、同分片训练并合并权重增量
- 五种可选训练范式与增量压缩编码（sparse/1-bit sign）
- 支持 NVIDIA CUDA、AMD ROCm/DirectML、Intel XPU、Apple MPS 与 CPU 后端
- 提供桌面窗口、headless CLI、--doctor 只读诊断与终端 TUI 仪表盘

## 适用场景

- 用个人闲置 GPU/CPU 参与集体训练一个开源 LLM
- 在无数据中心或无 API key 条件下组织联合训练实验
- 服务器/SSH 环境下 headless 长期挂机贡献训练轮次

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L116: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L124: 1. The client asks the server for a task and is placed in a pool of 3 volunteers with compatible hardware.
> L135: |NVIDIA|CUDA|GTX 10xx and older need the cu126 PyTorch build. 8-bit optimizer via `bitsandbytes`|

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 38 --> 259
    line [98, 114, 119, 121, 127, 131, 158, 56, 181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 241]
```

2026-10-27 98 → 2026-11-29 241（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f3b574a16d8a` · [字段定义](../../DATASET.md)*
