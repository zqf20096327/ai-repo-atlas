# adrienbrault/qwen3.8-27b-rtx5090

⭐ 28 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/adrienbrault/qwen3.8-27b-rtx5090) · 个人维护

**在 2×RTX 5090 上以 vLLM 服务 Qwen3.8-27B 的配置与实测记录**

该仓库提供在两张 RTX 5090 上用 vLLM v0.31.0（附补丁链）与 FlashInfer 服务 NVFP4 量化 Qwen3.8-27B 的启动脚本、打补丁的引擎构建与基准测量。配置含 262,144 token 窗口、NVFP4 KV 缓存分三级（GPU/16GiB 主机内存/300GB 磁盘）、检查点自带 MTP 头 3 token 投机解码。README 记录单流与 16 并发的解码/预填充吞吐、TTFT、工具评测与 GSM8K 分数，并说明测量方法。目标负载为少量并发的长上下文编码 agent。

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

- 提供带补丁链的 vLLM v0.31.0 服务镜像与启动/构建脚本
- NVFP4 KV 缓存三级分层：GPU 池 1,490,437 token + 16 GiB 主机内存 + 300 GB 磁盘（LRU 驱逐）
- 检查点自带 MTP 头投机解码（3 draft tokens，接受率 0.46–0.68）
- 记录单流与 16 并发的解码/预填充吞吐、TTFT 与 GSM8K/tool-eval 实测数据

## 适用场景

- 在双 RTX 5090 上本地部署 Qwen3.8-27B 服务编码 agent
- 参考其启动脚本与补丁链复现相同的推理配置
- 查找该硬件下长上下文并发的吞吐与容量基准数据

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Serving configuration, vLLM patches, launch scripts and measurements for Qwen3.8-27B, served as nvidia/Qwen3.8-27B-N
> L43: - Weights nvidia/Qwen3.8-27B-NVFP4, image `vllm-qwen38:v0310-r27c-A_S-BA4-L1a-ubplan` (vLLM v0.31.0, patches-v0310/
> L55: - **Engine**: vLLM v0.31.0 with the patches-v0310/ chain (0101 to 0162; PORT-STATUS.md says what each v0.29 patch b

## 星数曲线

```mermaid
xychart-beta
    title "adrienbrault/qwen3.8-27b-rtx5090 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `686c782db789` · [字段定义](../../DATASET.md)*
