# EncodexLabs/ZeroLattice

⭐ 11 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/EncodexLabs/ZeroLattice) · [官网](https://encodex.ai/zerolattice) · 组织维护

**在单张 RTX 5090 上运行 95B MoE 模型的零 PyTorch C++ 推理运行时**

面向 32 GB GDDR7 GPU 的本地推理运行时，将 mistralai/NemoChonk-Nano-95B-A7B-Preview（95.2B 混合 MoE）压缩至约 27 GiB 后全部驻留显存运行，README 给出解码/预填充吞吐、2M token 上下文驻留与 AIME、LiveCodeBench、SWE-bench 等基准数据。以 C++20/sm_120a 独立二进制实现，不依赖 PyTorch，通过 bootstrap/build 脚本从源码构建，提供 OpenAI 兼容的 /v1/chat/completions、/v1/responses 服务端点与 MCP 2.x 支持。限定单张 RTX 5090（sm_120a）硬件，需 CUDA 13.x 与 Linux 主机环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 95B 混合 MoE 单卡 32 GB 显存全驻留、0% 主机权重 offload
- 零 PyTorch C++20/sm_120a 独立二进制，README 报告约 422 MiB 主机 RSS、约 3.5 秒启动
- FP8/ZL2 双档旋转稀疏 KV，README 报告 2M token 单卡上下文驻留
- OpenAI 兼容 /v1/chat/completions 与 /v1/responses 端点，支持 Tekken v15 工具调用与 MCP 2.x

## 适用场景

- 在没有多卡服务器的情况下在单张 RTX 5090 上本地运行 95B MoE 模型
- 为代码 agent 提供 OpenAI 兼容的本地推理服务端点
- 需要长上下文（百万级 token）单卡驻留的场景

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: # ZeroLattice — 95B Hybrid MoE on One 32 GB RTX 5090
> L98: - **Drop-in serving APIs:** OpenAI-compatible **`/v1/chat/completions`** and **`/v1/responses`**, native **Tekken v
> L23: - **Zero PyTorch, bare-metal C++20:** Standalone `sm_120a` binary (`LDD_TORCH=0`) uses **`422.02 MiB` host RSS**, b

## 星数曲线

```mermaid
xychart-beta
    title "EncodexLabs/ZeroLattice 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1623dbc5d216` · [字段定义](../../DATASET.md)*
