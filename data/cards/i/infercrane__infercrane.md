# infercrane/infercrane

⭐ 330 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/infercrane/infercrane) · [官网](https://infercrane.com/) · 组织维护

**面向开发者的开源自托管 LLM 推理优化与验证平台**

在自控 GPU 上运行开源权重模型的推理优化平台：以当前部署为基线，提出引擎参数、投机解码草稿、FP8 权重与 KV cache 等优化方案；每个变更在独立服务器上对照实测、在全新机器上复核、用评分任务集校验答案质量，未通过则拒绝；上线时保留回退服务器并在回归时自动切回流量。控制平面、CLI、SDK 与 Terraform provider 以 Go 编写并开源（Apache-2.0），运行引擎本身不替换。托管控制台目前为 private beta。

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

- 每个优化变更对照当前部署实测、在全新服务器复核并校验答案质量
- 带回退与自动回滚的安全发布机制（Release Guard）
- 以 Go 编写的开源控制平面、CLI、SDK 与 Terraform provider
- 每个结果附带 receipt：预写规则、机器与各服务器结果

## 适用场景

- 在 Kubernetes 或自有云上以更低算力服务已运行的开源模型
- 从工作负载描述和预算出发获得带出处的起步部署配置
- 在 CI 中用 proof gate 校验模型或配置变更
- 从闭源 API 迁移到自托管开源模型并做金丝雀验证

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Open-source platform for running open-weight models on GPUs you control: serve them with less
> L41: - **Open source.** The control plane, CLI, SDKs and Terraform provider are Apache-2.0, written in
> L104: InferCrane runs vLLM and

## 星数曲线

```mermaid
xychart-beta
    title "infercrane/infercrane 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 371
    line [35, 36, 341, 339, 337, 335, 334, 333, 331, 330, 330]
```

2026-12-03 35 → 2027-01-01 330（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0a2521c78b35` · [字段定义](../../DATASET.md)*
