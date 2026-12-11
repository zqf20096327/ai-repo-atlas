# crusoecloud/crusoe-developer-hub

⭐ 37 · Jupyter Notebook · MIT · 推送 2026-12-10 · [GitHub](https://github.com/crusoecloud/crusoe-developer-hub) · [官网](https://discord.gg/tRKs5bMyry) · 组织维护

**在 Crusoe Cloud 上构建 AI 应用的开发者内容中心**

Crusoe Developer Hub 是面向在 Crusoe Cloud 上开发 AI 应用与基础设施的开发者内容仓库，发布三类内容：讲解原理的教程、端到端可运行的示例、以及与其他工具对接的集成包。内容按 Crusoe Cloud 两层组织：Infrastructure Cloud（GPU/CPU 虚拟机、Managed Kubernetes、Managed Slurm、存储网络）与 Intelligence Foundry（OpenAI 兼容 API 的托管推理、LoRA 无服务器微调）。仓库按目标分为 foundations/examples/integrations/solutions-library 四个目录，附首个 API 调用与基础设施开通的入门步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容推理端点，支持按 token 计费的无服务器推理与按 GPU 小时计费的专属部署
- LoRA 无服务器微调，接受 JSONL/Parquet 数据集（最大 16 GiB），一键部署结果
- 提供 GB200/B300/B200/H200/H100/A100/L40S 及 AMD MI355X/MI300X 等 GPU 实例选项
- 提供 CLI、Terraform provider、REST API 与 MCP server 等工具链

## 适用场景

- 在 Crusoe Cloud 上部署并调用开源权重模型
- 准备数据集后进行 LoRA 微调并部署检查点
- 开通 GPU 虚拟机或托管 Kubernetes/Slurm 集群做多节点训练
- 将 LangChain、LiteLLM、MLflow 等现有工具接入 Crusoe

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L15: The Crusoe Developer Hub is the technical home for developers building AI applications and infrastructure on Crusoe
> L207: - `foundations/` explains the mechanics: GPU kernels in Triton, quantization, LoRA and QLoRA, and, as the tracks g
> L209: - `integrations/` connects Crusoe to a tool you already use: LangChain, LiteLLM, MLflow, Google ADK, Postman, Hugg

## 星数曲线

```mermaid
xychart-beta
    title "crusoecloud/crusoe-developer-hub 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11 --> 39
    line [13, 18, 19, 20, 21, 22, 32, 37, 37]
```

2026-11-12 13 → 2026-12-11 37（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `52c3e5e16f6f` · [字段定义](../../DATASET.md)*
