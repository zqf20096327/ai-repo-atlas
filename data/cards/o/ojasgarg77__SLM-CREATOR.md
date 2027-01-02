# ojasgarg77/SLM-CREATOR

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ojasgarg77/SLM-CREATOR) · 个人维护

**在自有硬件上从零训练小型专用语言模型的本地训练器**

用 PyTorch 从随机初始化（非微调预训练模型）训练上限 100M 参数的小型文本语言模型，参数规模按用户硬件自动测算。流程包括：GPU 检测与选择（支持 NVIDIA 单卡已验证，AMD/CPU 路径待社区测试）、Rust 编写的 sizer_core 按显存、Chinchilla 时间预算、数据量和 100M 上限四重约束计算可行参数量、从零训练字节级 BPE 分词器（rayon 并行编码）、bf16 混合精度训练与推理规划。语料聚焦神经网络领域 arXiv 论文，含清洗与隔离管线。作者声明为个人学习项目，主要开发机无 GPU，训练在 RTX 3050（6 GB）笔记本上完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust sizer_core 按显存/时间/数据/上限四约束计算可行参数量
- 从零训练的字节级 BPE 分词器，rayon 并行编码并带 3 项测试
- 硬件检测与 bf16 TFLOPS 基准（10 次取中位数，含热身）
- arXiv 语料清洗管线含数学宏修复与隔离目录

## 适用场景

- 在自己的笔记本 GPU 上从零预训练一个专用小模型
- 按 VRAM 和训练时长预算自动确定模型参数规模
- 学习 LLM 预训练全流程（分词、训练、推理）的实现细节

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: This project trains a small text-only language model **from scratch** (random weight initialization, no fine-tuning 
> L13: I do not own a GPU for my primary development environment. Real training and benchmarking run locally on a laptop w
> L18: 2. **Sizing**: `sizer_core` (Rust) computes a feasible parameter count as the smallest of four limits:

## 星数曲线

```mermaid
xychart-beta
    title "ojasgarg77/SLM-CREATOR 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `165de9737063` · [字段定义](../../DATASET.md)*
