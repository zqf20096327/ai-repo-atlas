# infercrane/infercrane

⭐ 339 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/infercrane/infercrane) · [官网](https://infercrane.com/) · 组织维护

**开源 LLM 推理优化平台：在自己 GPU 上省算力并验证效果**

在用户自有 GPU/Kubernetes/AWS/RunPod 上运行开源权重模型的推理优化平台：从工作负载描述生成起始部署配置，提出引擎参数、投机解码草稿与 FP8 权重/KV 缓存等优化，每项变更在独立服务器上与现网副本对比测量、在新鲜服务器上复验并检查答案质量后才带回滚发布。控制平面、CLI、SDK 与 Terraform provider 以 Go 编写、Apache-2.0，另有私有测试阶段的托管面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变更验证机制：独立服务器对比、新鲜服务器复验、答案评分检查（1 分规则）
- 带回退与自动回滚的安全发布（Release Guard）
- 支持 vLLM 与 SGLang 原样运行，统一 OpenAI 兼容端点
- 提供 Python/npm SDK、CLI、GitHub Action、Terraform provider 与只读 MCP server

## 适用场景

- 在自己 Kubernetes 集群上以更少算力运行开源模型
- 从工作负载与预算出发规划首次开源模型部署
- 在 CI 中通过 Proof gate 校验模型或配置变更
- 把提示词与答案保留在自己网络内运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Open-source platform for running open-weight models on GPUs you control: serve them with less
> L41: - **Open source.** The control plane, CLI, SDKs and Terraform provider are Apache-2.0, written in
> L98: |**Start**: run an open model in your own cloud|Describe your workload, latency target and budget with `infercrane 

## 星数曲线

```mermaid
xychart-beta
    title "infercrane/infercrane 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 371
    line [40, 32, 33, 35, 36, 341, 339]
```

2026-11-13 40 → 2026-12-12 339（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4408b4379efa` · [字段定义](../../DATASET.md)*
