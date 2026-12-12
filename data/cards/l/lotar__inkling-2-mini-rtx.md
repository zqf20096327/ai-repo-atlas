# lotar/inkling-2-mini-rtx

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/lotar/inkling-2-mini-rtx) · 个人维护

**在单张 RTX 5090/PRO 6000 上本地运行 Inkling-2-Mini 的完整推理配方**

面向 RTX 5090（32 GB）与 RTX PRO 6000（96 GB）Blackwell 显卡的本地推理配方：组合 TensorFold v6h 引擎补丁（0054–0061）与两个 OpenAI 兼容代理（Verify Proxy v3.3 / Consensus Proxy v5.5），运行 Inkling-2-Mini（17.6B 总参/5.4B 激活 NVFP4 MoE，262K 上下文，DFlash2 投机解码）。安装流程为脚本构建 Docker 镜像、下载 Hugging Face 权重、docker compose 启动，暴露本地 OpenAI 兼容端点供任意客户端接入。要求 sm_120 GPU、CUDA 12.8+、NVIDIA Container Toolkit 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TensorFold v6h 引擎补丁：共享 KV 池、BF16 全注意力 KV、分页 KV 与 host RAM 溢出、CUDA-graph LRU 缓存
- OpenAI 兼容代理提供 consensus 路由、Loop-Guard、前缀保持上下文压缩与 context-clamp
- DFlash2 投机解码与 262,144-token 上下文支持
- 提供 SWE-bench Pro V2 HARD-51 基准复现与 Colab G4 切换脚本

## 适用场景

- 在单张 RTX 5090 或 RTX PRO 6000 上本地运行 262K 上下文的编码模型
- 把本地模型接入 Claude Code、mini-swe-agent、OpenHands 等 OpenAI 兼容客户端
- 复现或对比 SWE-bench Pro V2 HARD-51 基准结果
- 运行长上下文多轮编码代理与调试任务

## 场景标签

`编码 Agent` `推理引擎` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: `inkling-2-mini-rtx` is a complete open-source inference recipe combining custom **TensorFold `v6h`** CUDA/Zig engin
> L27: - **GPU:** NVIDIA Blackwell (`sm_120`) — **RTX 5090 (32 GB)** (64 GB+ system RAM recommended for 38 GiB pinned host

## 星数曲线

```mermaid
xychart-beta
    title "lotar/inkling-2-mini-rtx 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 51 --> 65
    line [52, 63, 64]
```

2026-12-09 52 → 2026-12-12 64（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `327062de24b7` · [字段定义](../../DATASET.md)*
