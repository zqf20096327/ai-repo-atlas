# adrienbrault/qwen3.8-27b-rtx5090

⭐ 28 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/adrienbrault/qwen3.8-27b-rtx5090) · 个人维护

**在 2×RTX 5090 上运行 Qwen3.8-27B 的 vLLM 服务配置与基准记录**

提供在两张 RTX 5090（SM120）上以 vLLM v0.31.0 + FlashInfer 补丁链服务 Qwen3.8-27B NVFP4 量化模型的完整配置：TP=2 容器镜像、启动脚本、262K 请求窗口与约 149 万 token 的 GPU KV 池，支持 MTP 投机解码、前缀缓存（主机内存与磁盘 KV 层）、视觉输入与 XML 工具调用。附解码/预填速率表与 BF16 保真度对比数据；要求 P2P 启用的双卡、64GB 主机内存，通过 GHCR Docker 镜像部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 TP=2 的 vLLM 补丁镜像与启动脚本，单请求窗口 262,144 token
- 1,490,437 token GPU KV 池，含 16 GiB 主机内存与 300 GB 磁盘 KV 分层
- 支持 MTP 投机解码、前缀缓存、视觉输入（每请求最多 32 图）与 XML 工具调用
- 附完整解码/预填速率表与对 BF16 的教师强制保真度测量

## 适用场景

- 在本地双 RTX 5090 上为长上下文编码 agent 提供并发推理服务
- 复现 NVFP4 + vLLM + MTP 在 SM120 显卡上的部署配置
- 参考公开的吞吐与 KV 池数据做本地部署容量规划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Serving configuration, vLLM patch chain, launch scripts, and benchmarks for Qwen3.8-27B on two NVIDIA RTX 5090 cards
> L7: **Goal.** Run concurrent long-context coding agents on two RTX 5090 cards and 64 GB of host RAM, balancing fidelity,
> L115: Requires x86-64 Linux, Docker with `--runtime nvidia`, two RTX 5090 cards with GPU P2P enabled (or `PCIE_IPC=0`), 

## 星数曲线

```mermaid
xychart-beta
    title "adrienbrault/qwen3.8-27b-rtx5090 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-03 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bf191cd3b136` · [字段定义](../../DATASET.md)*
