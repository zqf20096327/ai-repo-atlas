# Sisyphbaous-DT-Project/qwen4-35b-a3b-8gb-vram-512k-146toks

⭐ 55 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Sisyphbaous-DT-Project/qwen4-35b-a3b-8gb-vram-512k-146toks) · 个人维护 · 中文 README

**在低显存设备跑 Qwen4-35B 512K 长上下文的调优配置与指南**

围绕 Qwen4-35B-A3B（MoE）本地推理的配置仓库：提供在 4-16 GiB 显存、32 GiB 内存机器上运行 512K 长上下文的推理引擎配置文件、构建脚本与启动命令。核心机制包括 K8V4 混合精度 KV 压缩、16.25 GiB 全专家主机内存常驻池、显存热专家槽晋升、四核备料线程绑定与 DFlash2 投机解码，并附 RTX 4070 Laptop 8GB 实测吞吐数据与 8 条避坑调参指南。依赖 Strata engine 0.1.73 与 CUDA 13.2 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 512K 主档、128K 弹性档等多套 JSON 推理配置与启动脚本
- K8V4 KV 压缩 + 16.25 GiB 全专家内存常驻池实现零专家磁盘读取
- 覆盖 4/6/8/12/16 GiB 显存档位的参数适配速查表
- 附 OpenAI 兼容 API 与多模态视觉配置、SC117 无审查版权重方案

## 适用场景

- 在 8GB 显存笔记本上以 512K 上下文本地跑 Qwen4-35B
- 为不同档位显卡调整专家槽与 KV 驻留参数
- 搭建本地 OpenAI 兼容 API 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # Qwen4-35B-A3B on 8GB+ VRAM & 32GB RAM：512K 全能超频日用档（峰值 146.4 tok/s）
> L15: 这轮更新把 **512K 日用主档** 推上了一个全新台阶。以前 8 GiB 显卡跑 35B MoE 模型，长上下文和高速吐字往往互相掣肘：显存装不下全部专家，主机内存又只敢留一部分热专家补集，剩下的冷专家每次调用都得去翻 SSD
> L131: ## 构建与准备 Q4 权重

## 星数曲线

```mermaid
xychart-beta
    title "Sisyphbaous-DT-Project/qwen4-35b-a3b-8gb-vram-512k-146toks 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 54
    line [32, 34, 36, 41, 47, 49, 52]
```

2026-12-12 32 → 2026-12-19 52（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4976085d81eb` · [字段定义](../../DATASET.md)*
