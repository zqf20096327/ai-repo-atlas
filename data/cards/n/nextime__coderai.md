# nextime/coderai

⭐ 16 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/nextime/coderai) · [官网](https://aisbf.cloud/coderai/) · 个人维护

**多后端本地模型编排器：一个 OpenAI 兼容 API 调度本地与云 GPU 推理**

CoderAI 是一个多模态、多后端的模型编排器，对外暴露 OpenAI 兼容 API。它按每个模型的配置将请求路由到不同推理引擎（transformers、llama.cpp、vLLM、自研 C MoE 引擎等），支持 NVIDIA CUDA 与 AMD/Intel Vulkan 后端，可将一个模型分布到多机多卡，本地算力不足时按秒租用 RunPod GPU 并提供预算控制与闲置回收，多台 coderai 安装可通过 mDNS 自动组成集群。配置以 JSON 文件驱动，含 Web Studio UI 与管理面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 作为统一入口，按能力/负载/模型钉选路由到引擎、机器或云
- 支持 NVIDIA (CUDA)、AMD 与 Intel (Vulkan) GPU 后端及多 GPU 自动分配
- RunPod 云 GPU 按秒租用，带预算上限、冷启动回收与僵死 pod 清理
- 多机集群：GGUF 跨 llama.cpp RPC、HF 模型跨 vLLM/Ray 分布，LoRA 数据并行训练

## 适用场景

- 在本地异构 GPU 上统一跑文本/图像/语音/嵌入等多种模型
- 本地显存不够时自动溢出到租用云 GPU 并控制花费
- 把局域网内多台机器组合成一个推理集群

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: A multimodal and multi-backend local model orchestrator with an OpenAI-compatible API server to run models on local 
> L19: - **OpenAI-Compatible API**: Drop-in replacement for OpenAI's API endpoints
> L20: - **Orchestration**: one front routes every request to the right runtime, card, machine or

## 星数曲线

```mermaid
xychart-beta
    title "nextime/coderai 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `54bcf9455224` · [字段定义](../../DATASET.md)*
