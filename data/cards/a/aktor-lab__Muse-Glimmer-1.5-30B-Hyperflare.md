# aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare

⭐ 16 · Shell · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare) · [官网](https://aktorlab.com) · 组织维护

**在 NVIDIA Blackwell GPU 本地部署 Muse-Glimmer-30B 的量化运行配方**

为 meta Muse-Glimmer-1.5-30B 模型提供的 EXL3 量化权重与 Hyperflare（Rust Helios）推理栈部署脚本集合：install.sh 检测 GPU 后按显存档位（16/24/32 GB、RTX PRO 6000、DGX Spark）自动选择 bpw、上下文长度与并发参数，导出本地核心并在 127.0.0.1:8000 提供兼容 OpenAI 的端点；默认启用混合 FP8 KV 缓存与 DFlash-2 投机解码，附各档位实测吞吐与显存占用数据。依赖 Blackwell GPU（sm_120/sm_121）、CUDA 13.0+、Python 3.12（uv）与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.sh 自动检测 GPU 档位并选择对应 bpw/上下文/并发配置
- 混合 FP8 KV 缓存：39 层滑窗固定环形 + 13 层全局 FP8 分页
- 支持 DFlash-2 投机解码与可选 --two-stage-lm-head 零拷贝草稿头
- 提供 5 个 bpw 档位（3.0–6.0）与配套 EXL3 草稿模型

## 适用场景

- 在 RTX 50 系/DGX Spark 本地运行 30B 多模态模型
- 为本地 LLM 服务配置指定显存预算下的量化方案
- 用兼容 OpenAI 的本地端点接入应用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Run Meta Superintelligence Labs' **`meta-models/Muse-Glimmer-1.5-30B`** (29.78B dense hybrid multimodal model with 
> L21: `./install.sh` checks your GPU (no `sudo`, never touches drivers/CUDA), clones the pinned Hyperflare stack, downloa

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [15, 14, 16, 16]
```

2026-12-24 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c24a57cbb905` · [字段定义](../../DATASET.md)*
