# aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare

⭐ 14 · Shell · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare) · [官网](https://aktorlab.com) · 组织维护

**在 NVIDIA Blackwell GPU 本地运行 Muse-Glimmer-30B 的部署配方**

为 meta-models/Muse-Glimmer-1.5-30B 提供 EXL3 量化权重与 Hyperflare（Rust Helios）serving 配方：install.sh 检测 GPU 后按显存档位自动选择 bpw、上下文长度与并发参数，导出文本核心并启动 OpenAI 兼容端点（127.0.0.1:8000/v1）。附手动三步安装、1-prompt coding agent 安装文本，以及各档位实测吞吐、VRAM 峰值与 KL 指标清单。限定 Blackwell GPU（sm_120/sm_121）、CUDA 13.0+、Python 3.12 与 Rust 工具链，每个 checkpoint 需 >=25 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GPU 显存档位自动选择 bpw/上下文/并发配置的 install.sh
- 默认混合 FP8 KV cache 布局（SWA 环形缓冲 + 全局层分页）
- 支持 DFlash-2 投机解码与可选 --two-stage-lm-head
- 提供多档位实测吞吐、VRAM 峰值与 KL 校验数据

## 适用场景

- 在 RTX 50 系/DGX Spark 上本地部署 Muse-Glimmer-1.5-30B
- 为不同显存档位选择量化位宽与 KV cache 配置
- 获取带验证数据的本地推理吞吐基线

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Run Meta Superintelligence Labs' **`meta-models/Muse-Glimmer-1.5-30B`** (29.78B dense hybrid multimodal model with 
> L21: `./install.sh` checks your GPU (no `sudo`, never touches drivers/CUDA), clones the pinned Hyperflare stack, downloa
> L91: ## Verified Speeds at a Glance

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-24 15 → 2026-12-28 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec8e4d8cd167` · [字段定义](../../DATASET.md)*
