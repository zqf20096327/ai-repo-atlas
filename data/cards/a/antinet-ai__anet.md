# antinet-ai/anet

⭐ 10 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/antinet-ai/anet) · [官网](https://antinet.co/docs) · 组织维护

**本地 AI agent 的低延迟推理引擎**

面向本地 AI agent 场景的推理引擎，支持在 CPU、GPU、NPU、加速卡和微控制器上运行与提供服务开放权重模型。提供脚本化安装、模型拉取（含 Hugging Face 仓库与 GGUF 导入）、本地聊天、与 Claude/Codex 等编码工具对接，并通过 OpenAI 兼容的本地 API 供代码调用。另提供企业安装路径（--enterprise，管理员方式导入与运行模型）。README 给出与 Ollama 的 CPU 吞吐与延迟基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CPU/GPU/NPU/加速卡/微控制器多硬件运行
- 提供 OpenAI 兼容的本地 API（127.0.0.1:11434/v1）
- anet pull 支持从 Hugging Face 仓库拉取模型，anet import 支持 GGUF 导入
- 提供 --enterprise 企业安装与管理员模式导入/运行

## 适用场景

- 在本地硬件上运行与提供开放权重模型服务
- 为本地 AI agent 提供低延迟推理后端
- 企业内网通过管理员方式统一导入和运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Specialized inference engine for local AI agents.
> L6:  Run &amp; serve open weight and ML models safely on CPUs, GPUs, NPUs, accelerator cards and microcontrollers.
> L58: client = OpenAI(base_url="http://127.0.0.1:11434/v1", api_key="none")

## 星数曲线

```mermaid
xychart-beta
    title "antinet-ai/anet 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1404311ad5fd` · [字段定义](../../DATASET.md)*
