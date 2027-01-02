# SachekDenis/SpinorMind

⭐ 49 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SachekDenis/SpinorMind) · 个人维护

**本地 LLM 推理引擎：以物理机制降低 35B MoE 长上下文内存占用**

一个 C++/CUDA 编写的本地推理引擎与配套架构论文，将基于 Qwen4-35B-A3B GGUF 权重转换后以自研格式运行；核心机制包括 Barnes-Hut 注意力、E8 量化 MoE 缓存、NVMe 分级 KV 存储、YaRN 外推与 CUDA Graphs。README 报告在 16 GB 笔记本纯 CPU 路径与 RTX 4080 单卡路径下的吞吐、内存与召回指标。安装方式为 MSVC 2022 构建（可 -CpuOnly/-Avx2 编译），目前仅见 Windows PowerShell 构建脚本与可执行文件运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Qwen4-35B-A3B GGUF 到 .sq4x/.sq4e 格式的转换脚本
- 支持纯 CPU（AVX-512/AVX2）与 CUDA 两条构建路径，-CpuOnly 无需 NVIDIA GPU
- 通过 --nvme-kv/--moe-cache 等参数支持百万 token 上下文与 RAM/VRAM/NVMe 分级缓存
- 附论文（paper/SPINORMIND_PAPER.md）与 6 条数学定理证明、results/verified_metrics.json 指标文件

## 适用场景

- 在 16 GB 内存笔记本上以纯 CPU 运行 35B MoE 模型
- 在单张 16 GB VRAM 消费级 GPU 上加载全部 MoE 专家做长上下文推理
- 需要超长上下文（10万至百万 token）的本地推理实验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L71: ## Quick Start
> L75: .\engine\build.ps1                # Builds CPU V6.3 AVX-512-VNNI + CUDA V6.3 sm_89 + V5 Physical Emulator into .\bi
> L86: ### 3. Run Million-Token Inference

## 星数曲线

```mermaid
xychart-beta
    title "SachekDenis/SpinorMind 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 50
    line [38, 43, 46, 47, 49, 49]
```

2026-12-27 38 → 2027-01-02 49（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `076d708f926b` · [字段定义](../../DATASET.md)*
