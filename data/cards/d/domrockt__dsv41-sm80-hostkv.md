# domrockt/dsv41-sm80-hostkv

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/domrockt/dsv41-sm80-hostkv) · 个人维护

**在 4×80GB SM80 GPU 上以主机内存 KV 池运行 DeepSeek-V4.1-Flash 的 vLLM 补丁集**

为 SM80（Ampere）GPU 上的 vLLM 分支（canoziia/vllm-sm80）提供补丁：引入主机内存 KV 池，以及带校验的 RAM 与 NVMe 缓存层，使 4×80GB GPU 上的活跃上下文从 2.6M-3.3M token 提升至 3.8M-7.9M。包含补丁及测试、可复现的 Dockerfile、启动脚本、基准工具与文档。要求 4×SM80 80GB GPU、约 90GiB 可用主机内存、Docker 与 NVIDIA Container Toolkit；模型检查点需按其自身许可单独下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 主机内存 KV 池与 RAM/NVMe 两级缓存，会话从 RAM 返回约 0.5 秒/115k token
- 活跃上下文 3.8M-7.9M token，最近 1.8M token 保留在 GPU 上
- NVMe 块带校验和，校验失败的块重新计算而非使用
- AGENTS.md 与 llms.txt 面向语言模型与编码 agent 提供文档索引

## 适用场景

- 在本地 4×SM80 80GB GPU 服务器上部署 DeepSeek-V4.1-Flash 长上下文推理服务
- 多个用户并发携带长文档会话而 GPU 显存不足时继续服务
- 复现或对比所发布的吞吐与上下文容量基准数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: This repository adds a host-RAM KV pool and verified RAM and NVMe cache tiers to
> L12: canoziia/vllm-sm80, a vLLM fork for GPUs of the Ampere (SM80) generation. It contains
> L210: - vLLM, the inference engine.

## 星数曲线

```mermaid
xychart-beta
    title "domrockt/dsv41-sm80-hostkv 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6ef603c70183` · [字段定义](../../DATASET.md)*
